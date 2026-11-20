# 정기결제 연동

## 정기결제 서비스 연동

나이스페이먼츠 for StartUp 서비스는 가맹점의 정기결제 서비스를 위해 빌링 결제창과 빌키 확정, 빌키 승인, 빌키 삭제 API를 제공하고 있습니다.

정기결제는 아래 순서로 연동합니다.

1. [빌링 결제창 호출](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌링-결제창-호출): 결제자가 빌링 결제창에서 결제수단을 인증합니다.
2. [빌키 확정](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-확정): 가맹점 서버가 인증 결과의 tid로 BID를 발급받습니다.
3. [빌키 승인](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-승인): 결제일마다 BID로 결제를 요청합니다.
4. [빌키 삭제](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-삭제): 구독을 해지하면 BID를 삭제합니다.

```mermaid
sequenceDiagram
    actor Customer as 고객
    participant Browser as 가맹점 웹
    participant Merchant as 가맹점 서버
    participant NICEPAY as NICEPAY

    Note over Customer,NICEPAY: 1. 빌링 결제창 호출
    Customer->>Browser: 정기결제 등록 요청
    Browser->>NICEPAY: 빌링 결제창 호출<br/>AUTHNICE.requestPay({isBill: "Y", amount: 0})
    Customer->>NICEPAY: 결제수단 인증
    NICEPAY->>Merchant: 인증 결과 POST (returnUrl)<br/>{authResultCode, tid, isBill: "Y", signature}
    Merchant->>Merchant: 금액, 주문번호, signature 검증

    Note over Customer,NICEPAY: 2. 빌키 확정 (인증 후 10분 안)
    Merchant->>NICEPAY: 빌키 확정 요청<br/>POST /v1/subscribe/{tid}/issue
    NICEPAY-->>Merchant: 빌키 확정 결과<br/>{resultCode, bid, status: issued}
    Merchant->>Merchant: BID 저장

    Note over Customer,NICEPAY: 3. 빌키 승인 (결제일마다)
    Merchant->>NICEPAY: POST /v1/subscribe/{bid}/payments

    Note over Customer,NICEPAY: 4. 빌키 삭제 (구독 해지)
    Merchant->>NICEPAY: POST /v1/subscribe/{bid}/expire
```

> **중요한 고려사항**
> - Server 승인 모델(2transaction)로 발급된 clientId에서만 사용할 수 있습니다.
> - 빌링 결제창 인증이 성공해도 BID는 발급되지 않습니다. 인증 후 **10분 안에** 빌키 확정 API를 호출해야 합니다.
> - 인증 결과의 tid로 승인 API(`/v1/payments/{tid}`)를 호출하면 `U158`로 거절됩니다.
> - 결제자의 카드정보는 빌링 결제창에서만 입력되며, 가맹점은 카드정보를 받거나 저장하지 않습니다.

---

### 빌링 결제창 호출

- [빌링 결제창 요청 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌링-결제창-요청-명세)

빌링 결제창은 정기결제에 쓸 결제수단을 결제자가 인증하는 결제창입니다. 결제창 JS는 일반결제와 같고, `isBill`과 `amount`만 다르게 보냅니다.

빌링 결제창을 지원하는 결제수단은 아래와 같습니다.

| method        | 결제수단            | mallUserId |
|---------------|-----------------|------------|
| card          | 신용카드            | 선택         |
| kakaopay      | 카카오페이           | 필수         |
| naverpayCard  | 네이버페이-신용카드      | 필수         |
| naverpayPoint | 네이버페이-포인트       | 필수         |
| tosspay       | 토스페이            | 필수         |

#### 1. 빌링 결제창 호출

```html
<script src="https://pay.nicepay.co.kr/v1/js/"></script>
<script>
function billing() {
  AUTHNICE.requestPay({
    clientId: 'R2_xxxxxxxxxxxxxxxx',
    method: 'card',
    isBill: 'Y',                                  // (1) 빌링 결제창 호출
    amount: 0,                                    // (2) 빌링 결제창은 0원
    orderId: '{가맹점의 주문번호}',               // (3) 요청마다 고유한 값
    goodsName: '정기구독',
    mallUserId: '{가맹점의 회원 ID}',             // (4) 간편결제는 필수
    returnUrl: 'https://your.site.com/billing/return',
    fnError: function (result) {
      alert('개발자확인용 : ' + result.errorMsg + '')
    }
  });
}
</script>
```

- (1): `isBill: 'Y'`
    - 빌링 결제창으로 호출합니다.
    - 일반결제에서는 `isBill`을 보내지 않습니다.
- (2): `amount: 0`
    - 빌링 결제창은 0원으로 호출합니다. 0원이 아니면 결제창이 열리지 않습니다.
- (3): `orderId`
    - 요청마다 새 orderId를 보냅니다.
    - 이미 쓴 orderId는 다시 쓰지 않습니다.
- (4): `mallUserId`
    - 카카오페이, 네이버페이, 토스페이는 필수입니다. 20바이트 이하로 보냅니다.

#### 2. 인증 결과 검증

인증이 끝나면 `returnUrl`로 인증 결과가 POST됩니다. 응답 항목은 [결제창(2transaction) 응답](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#응답-명세-server-승인-모델)과 같고, 인증에 성공하면 `isBill: "Y"`가 추가됩니다.

- `authResultCode`가 `0000`인지 확인합니다.
- `amount`(0), `orderId`가 가맹점이 생성한 결제정보와 같은지 확인합니다.
- `signature`가 `hex(sha256(authToken + clientId + amount + SecretKey))`와 같은지 확인합니다.

검증이 끝나면 인증 결과의 tid로 [빌키 확정](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-확정)을 요청합니다.

---

### 빌키 확정

- [빌키 확정 API 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키확정)

빌키 확정은 빌링 결제창 인증 결과의 tid로 BID를 발급받는 API입니다. 인증 후 10분 안에 호출해야 합니다.

#### 1. 빌키 확정 요청

```bash
curl --request POST --url 'https://api.nicepay.co.kr/v1/subscribe/{tid}/issue' # (1) 빌키 확정을 위한 endpoint
--header 'Content-Type: application/json' 
--header 'Authorization: Basic ZWVjOGQzNTA4Y2IwNDI1ZGI5NTViMzBi...' 
--data '{
	"amount":0                                     # (2) 0원
	,"ediDate":"2026-11-20T10:00:00.000+09:00"     # (3) 전문생성일시
	,"signData":"{위변조 검증 Data}"               # (4) 위변조 검증 Data
}'
```

- (1): `curl --request POST --url 'https://api.nicepay.co.kr/v1/subscribe/{tid}/issue'`
    - {tid}는 빌링 결제창 `returnUrl`로 받은 tid 값으로 대체
- (2): `"amount":0`
    - 0이 아니면 `U502`로 거절됩니다.
- (3): `"ediDate"`
    - 필수 값, ISO 8601 형식
- (4): `"signData"`
    - 필수 값, `hex(sha256(tid + amount + ediDate + SecretKey))`

#### 2. 빌키 확정 응답

성공 여부는 HTTP 상태가 아니라 `resultCode`로 판정합니다.

```bash
{
  "resultCode": "0000",
  "resultMsg": "{결과 메시지}",
  "tid": "{거래번호}",
  "orderId": "{가맹점의 주문번호}",
  "bid": "BIKY{나이스페이먼츠가 발급한 빌키}", # (1) 빌키
  "authDate": "{인증일자}",
  "cardCode": "{카드사 코드}",
  "cardName": "{카드사 이름}",
  "messageSource": "nicepay",
  "mallUserId": "{가맹점의 회원 ID}",
  "status": "issued"                          # (2) 빌키 확정 결과
}
```

- (1): `"bid"`
    - [빌키 승인](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-승인), [빌키 삭제](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-삭제) 요청에 사용합니다. 가맹점 서버에 안전하게 저장하고 브라우저로 전달하지 않습니다.
- (2): `"status"`
    - `issued`: 발급, `failed`: 실패

#### 3. 응답을 받지 못한 경우

- 같은 tid로 빌키 확정 API를 다시 호출합니다. 이미 발급된 tid면 처음 확정 응답과 같은 응답을 받습니다.
- 같은 tid의 빌키 확정 결과는 빌키 확정 결과 조회(`GET /v1/subscribe/{tid}/issue`)로도 확인할 수 있습니다. 결과 조회는 확정 상태를 바꾸지 않습니다.

<details>
<summary>빌키 확정 응답코드</summary>

| resultCode | 설명                                | 조치                                  |
|------------|-----------------------------------|-------------------------------------|
| 0000       | 정상 처리되었습니다.                       | BID를 저장합니다.                         |
| U100       | {0} 필수입력항목이 누락되었습니다.              | 요청 값을 확인합니다.                        |
| U119       | 지원하지 않는 지불수단입니다.                  | 빌링 결제창 호출부터 다시 진행합니다.               |
| U120       | TID가 유효하지 않습니다.                    | returnUrl로 받은 tid를 그대로 전달합니다.        |
| U121       | 인증 요청내역이 존재하지 않습니다.               | 인증한 clientId로 호출합니다. (HTTP 404)     |
| U155       | 2TR 빌링 인증 결과가 아닙니다.               | 빌링 결제창(`isBill: "Y"`)의 tid만 전달합니다.   |
| U156       | 빌키 발급을 처리하고 있습니다. 잠시 뒤 다시 요청해 주세요. | 잠시 뒤 같은 tid로 다시 호출합니다.              |
| U157       | 인증 뒤 빌키 발급 유효시간이 지났습니다.           | 빌링 결제창 호출부터 다시 진행합니다.               |
| U159       | 빌키 발급 결과를 저장하지 못해 발급에 실패했습니다.      | 빌링 결제창 호출부터 다시 진행합니다.               |
| U162       | 빌키 발급을 요청하기 전입니다.                 | (결과 조회) 빌키 확정 API를 호출합니다.           |
| U163       | 빌키 발급 결과를 확인할 수 없습니다.              | 나이스페이에 문의합니다.                       |
| U312       | SIGN DATA 검증에 실패하였습니다.             | signData 생성규칙을 확인합니다.               |
| U502       | 요청 금액이 올바르지 않습니다.                 | amount를 0으로 전달합니다.                  |
| 9999       | 일시적인 오류가 발생하였습니다.                 | 같은 tid로 다시 호출해 `status`를 확인합니다.     |

표에 없는 `resultCode`가 올 수 있습니다(결제수단사 응답 코드 등). `status`가 `failed`이면 빌키 확정이 실패한 것이므로 빌링 결제창 호출부터 다시 진행합니다.

</details>

---

### 빌키 승인

- [빌키 승인 API 요청 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키승인)

빌키 승인은 정기 결제 서비스를 구축하기 위해 실제 승인 요청하는 과정의 API 입니다.

[빌키 확정](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-확정)을 통해 발급 받은 BID를 통해 빌키 승인을 요청합니다.

```bash
curl --request POST --url 'https://api.nicepay.co.kr/v1/subscribe/{bid}/payments' # (1) 빌키 승인을 위한 endpoint
--header 'Content-Type: application/json' 
--header 'Authorization: Basic ZWVjOGQzNTA4Y2IwNDI1ZGI5NTViMzBi...' 
--data '{
	"orderId":"{가맹점의 API 요청 식별자}" # (2) 가맹점에서 빌키 승인 요청을 위한 고유 요청 식별자
	,"amount":1004
	,"goodsName":"정기결제 상품"
	,"cardQuota":0            # (3) 할부개월수 (0: 일시불, 01~12: 개월수)
	,"useShopInterest":false  # (4) 상점 분담 무이자 설정 여부 (true: 무이자 , false: 유이자)
}'
```

- (1): `curl --request POST --url 'https://api.nicepay.co.kr/v1/subscribe/{bid}/payments'`
    - 빌키 승인을 위한 endpoint
    - {bid}는 [빌키 확정](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-확정)을 통해 발급 받은 BID 값으로 대체

- (2): `"orderId":"{가맹점의 API 요청 식별자}"`
    - 가맹점에서 빌키 승인 요청을 위한 고유 요청 식별자
    - 요청 데이터의 정합성을 검증 하기 위한 SignData를 생성하기 위한 필수 요소

- (3): `"cardQuota":0`
    - 할부개월수 (0: 일시불, 01~12: 개월수)

- (4): `"useShopInterest":false`
    - 상점 분담 무이자 설정 여부 (true: 무이자 , false: 유이자)

- [빌키 승인 응답](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#응답-명세-body)

빌키 승인 응답은 신용카드 결제 처리에 대한 결과를 나타냅니다.

```bash
{
  "resultCode": "0000",
  "resultMsg": "정상 처리되었습니다.",
  "tid": "{나이스페이먼츠가 발급한 빌키 승인에 대한 TransactionId}", # (1) 빌키 승인 성공시 발급된 TransactionId
  "cancelledTid": null,
  "orderId": "{가맹점의 API 요청 식별자}", # (2) 가맹점에서 빌키 승인 요청을 위한 고유 요청 식별자
  "ediDate": "2023-12-26T10:53:30.151+0900",
  "signature": "{데이터 검증을 위한 시그니처 정보}",
  "status": "paid",
  "paidAt": "2023-12-26T10:53:29.000+0900",
  "failedAt": "0",
  "cancelledAt": "0",
  "payMethod": "card",
  "amount": 1004,
  "balanceAmt": 1004,
  "goodsName": "정기결제 상품",
  "mallReserved": null,
  "useEscrow": false,
  "currency": "KRW",
  "channel": null,
  "approveNo": "{승인 번호}",
  "buyerName": null,
  "buyerTel": null,
  "buyerEmail": null,
  "receiptUrl": "https://npg.nicepay.co.kr/issue/IssueLoader.do?type=0&innerWin=Y&TID={나이스페이먼츠가 발급한 빌키 승인에 대한 TransactionId}",
  "mallUserId": null,
  "issuedCashReceipt": false,
  "coupon": {
    "couponAmt": 0
  },
  "card": { # (3) 카드 정보
    "cardCode": "06",
    "cardName": "신한",
    "cardNum": "123456******1234",
    "cardQuota": 0,
    "isInterestFree": false,
    "cardType": "credit",
    "canPartCancel": true,
    "acquCardCode": "06",
    "acquCardName": "신한"
  },
  "bid": "BIKY{나이스페이먼츠가 발급한 빌키}",
  "messageSource": "nicepay"
}
```

- (1): `"tid": "{나이스페이먼츠가 발급한 빌키 승인에 대한 TransactionId}"`
    - 빌키 승인 성공시 발급된 TransactionId
    - 빌키 승인 요청에 대한 응답으로 나이스페이먼츠가 발급한 TransactionId
    - 해당 TransactionId를 통해 결제 취소 요청이 가능합니다.
- (2): `"orderId": "{가맹점의 API 요청 식별자}"`
    - 가맹점에서 빌키 승인 요청을 위한 고유 요청 식별자
- (3): `"card": {카드 정보}`
    - 카드 정보
    - 카드번호(cardNum)는 앞 6자리와 뒤 4자리를 제외한 나머지를 *로 마스킹 처리됩니다.

---

### 빌키 삭제

- [빌키 삭제 API 요청 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키삭제)

빌키 삭제는 정기결제를 위해 발급 받았던 빌키를 삭제하기 위한 API 입니다.

삭제처리가 이루어진 BID로는 빌키 승인요청이 불가합니다.

```bash
curl --request POST --url 'https://api.nicepay.co.kr/v1/subscribe/BIKY{나이스페이먼츠가 발급한 빌키}/expire' \ # (1) 빌키 삭제를 위한 endpoint
--header 'Authorization: Basic ZWVjOGQzNTA4Y2IwNDI1ZGI5NTViMzBi...' \
--header 'Content-Type: application/json' \
--data '{
  "orderId":"{가맹점의 API 요청 식별자}", # (2) 가맹점에서 빌키삭제 요청을 위한 고유 요청 식별자 (signData 생성을 위해 필수 값)
  "returnCharSet":"UTF-8"
}'
```

- (1): `curl --request POST --url 'https://api.nicepay.co.kr/v1/subscribe/BIKY{나이스페이먼츠가 발급한 빌키}/expire'`
  - 빌키 삭제를 위한 endpoint
  - {bid}는 [빌키 확정](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-확정)을 통해 발급 받은 BID 값으로 대체

- (2): `"orderId":"{가맹점의 API 요청 식별자}"`
  - 가맹점에서 빌키 승인 요청을 위한 고유 요청 식별자
  - 요청 데이터의 정합성을 검증 하기 위한 SignData를 생성하기 위한 필수 요소

- [빌키 삭제 API 응답 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#응답-명세-body-1)

```bash
{
  "resultCode": "0000",
  "resultMsg": "정상 처리되었습니다.",
  "tid": "{나이스페이먼츠가 발급한 빌키삭제에 대한 TransactionId}",
  "orderId": "{가맹점의 API 요청 식별자}",
  "bid": "BIKY{나이스페이먼츠가 발급한 빌키}",
  "authDate": "2023-12-26T11:12:00.750+0900"
}
```
