## 샌드박스 인증 & 승인 서비스 연동하기

### 2 Transaction 연동하기

2 Transaction 연동이란, [인증 및 승인에 대한 개념 이해하기](https://github.com/nicepayments/nicepay-manual/wiki/concept_auth_and_approve)
에서 인증, 승인 각각 가맹점이 연동하는 것을 의미합니다.

고객의 입장에서는 주문 결제를 한번 수행하지만 가맹점 입장에서는 결제창(인증) 요청 및 응답 후, 승인 요청 및 응답으로 트랜잭션을 설계해야 합니다.

### API 키 준비

가맹점 테스트 상점의 Server 승인 & basic 인증으로 발급 받은 clientId 및 secretKey로 아래 연동을 진행합니다.

### 인증(결제창) 요청

- [2 Transaction 인증 요청](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EC%9A%94%EC%B2%AD-%EB%AA%85%EC%84%B8)

- 결제창 JS SDK 삽입

```html

<script src="https://pay.nicepay.co.kr/v1/js/"></script> // (1)
```

- (1): `https://pay.nicepay.co.kr/v1/js/`
    - 가맹점이 결제창을 일관되고 효율적으로 사용할 수 있도록 정의한 JS SDK

- 결제창 JS 호출 코드

```html

<script src="https://pay.nicepay.co.kr/v1/js/"></script>
<script>
    function serverAuth() {
        AUTHNICE.requestPay({                               // (1) 나이스페이먼츠 결제창 호출 함수
            clientId: 'S2_xxx',                             // (2) 가맹점 샌드박스 2Transaction(Server 승인 & basic 인증)
            method: 'card',                                 // (3) 고객 결제 수단
            orderId: 'your-unique-orderid',                 // (4) 가맹점 고유 주문정보
            amount: 1004,                                   // (5) 가맹점 상품 금액
            goodsName: '나이스페이-상품',                   // (6) 가맹점 상품 명
            returnUrl: 'http://localhost:4567/serverAuth'   // (7) 가맹점 인증 결과 응답받을 URL
        });
    }
</script>
```

- (1): `AUTHNICE.requestPay`
    - 나이스페이먼츠 결제창 호출 함수
- (2): `clientId: 'S2_xxx'`
    - 가맹점 테스트 상점의 key 정보에서 발급 받은 clientId
- (3): `method: 'card'`
    - 고객이 선택한 결제 수단
    - [샌드박스에서 제공하는 인증 결제창 결제수단](https://github.com/nicepayments/nicepay-manual/wiki/%EC%83%8C%EB%93%9C%EB%B0%95%EC%8A%A4-%EA%B2%B0%EC%A0%9C%EC%B0%BD)
- (4): `orderId: 'your-unique-orderid'`
    - 가맹점 고유 주문정보
    - 나이스페이먼츠에서 가맹점이 요청한 결제 요청이 중복처리가 되지 않도록 검증
- (5): `amount: 1004`
    - 결제 금액
    - 가맹점에서 판매하는 상품 금액
- (6): `returnUrl: 'http://localhost:4567/serverAuth'`
    - 가맹점에서 인증에 대한 응답 결과를 반환 받을 URL
    - [2 Transaction 인증 응답](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EC%9D%91%EB%8B%B5-%EB%AA%85%EC%84%B8-server-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8)

> 인증 요청에 대한 F&Q

<details>
    <summary>Q1. [P006]. clientId가 유효하지 않습니다.(GID 획득 실패)</summary>
    <div>
        A. 샌드박스 서비스에 <strong>운영 ClientId를 입력하지 않았는지 확인</strong>이 필요합니다. <br/> 샌드박스 clientId는 <strong>S1_</strong> or <strong>S2_</strong> 으로 시작합니다.
    </div>
</details>

---

### 인증 응답

- 인증 응답 명세
    - [2 Transaction 인증 응답](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EC%9D%91%EB%8B%B5-%EB%AA%85%EC%84%B8-server-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8)

인증 요청이 정상적인 처리가 되었다면 인증 요청시 `returnUrl` 필드에 기입한 URL로 인증에 대한 응답 결과를 받을 수 있습니다.

```text
MIME 유형: application/x-www-form-urlencoded
authResultCode: 0000                                                    // (1)
authResultMsg: 인증 성공
tid: {{인증 성공에 대한 TID 30자}}                                      // (2)
clientId: {{S2_xxx server 승인 & basic 인증}}
orderId: {{가맹점 고유 주문번호}}
amount: 1004
authToken: {{NICEUNTxxx 40자}}
signature: {{hex(sha256(authToken + clientId + amount + secretKey}}     // (3)
```

- (1): `authResultCode: 0000`
    - 인증 결과 코드
    - 성공 시 "0000"을 반환합니다.
- (2): `tid: {{인증 성공에 대한 TID 30자}}`
    - 인증 성공 시 승인 요청을 위한 트랜잭션 ID
    - 거래 요청 및 취소, 거래조회 등으로 사용가능한 ID 입니다.
- (3): `signature: {{hex(sha256(authToken + clientId + amount + secretKey}}`
    - 응답의 무결성을 검증하기 위한 서명 값
    - 인증 응답에 대해 가맹점은 데이터 유효성 검증 가능

> 인증 응답 시점에서 결제가 발생하지 않습니다. <br/>
> **샌드박스 환경**에서는 발급된 TID로 승인 요청 시, 승인응답 샘플 데이터를 반환합니다. <br/>
> **운영 서비스 환경**에서는 발급된 TID로 승인 요청 시, 카드사에 인증된 결제를 고객에게 결제금액을 청구하도록 요청하여 결제가 완료됩니다. <br/>

---

### 승인 요청

- [2 Transaction 승인 요청](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EC%9A%94%EC%B2%AD-%EB%AA%85%EC%84%B8-1)

- 승인 요청 curl

```bash
curl -request POST 
--url 'https://api.nicepay.co.kr/v1/payments/{tid}' \   # (1)
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Basic {base64(clientId:secretKey)}' \                  # (2)
--data '{
  "amount": 1004                                                          # (3)
}'
```

- (1): `--url 'https://api.nicepay.co.kr/v1/payments/{tid}'`
    - 승인요청 API 호출
    - 샌드박스 승인 요청 URL (https://sandbox-api.nicepay.co.kr/v1/payments/{tid})
    - 인증 응답 결과로 받은 TID를 사용하여 결제 요청
- (2): `--header 'Authorization: Basic {base64(clientId:secretKey)}'`
    - 승인 요청 시 특정 가맹점의 인가 처리
    - Server 승인 & basic 인증으로 발급 받은 키 정보로 base64 인코딩
- (3): `"amount": 1004`
    - 결제 금액
    - 승인 요청을 위한 필수 값

#### Token 만들기

- Terminal에서 base64 인코딩하기

```bash
echo -n 'clientId:secretKey' | base64
```

- Windows powerShell을 이용한 인코딩

```bash
powershell "[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('clientId:secretKey'))"
```

### 승인 응답

- [2 Transaction 승인 응답](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EC%9D%91%EB%8B%B5-%EB%AA%85%EC%84%B8)


