## 운영 인증 & 승인 서비스 연동하기

### 1 Transaction 연동하기

**1 Transaction 결제 방식**은 나이스페이먼츠에서 **'인증'** 과 **'승인'** 단계를 모두 처리하는 서비스입니다. 

이는 **2 Transaction 방식**에서 가맹점이 따로 처리해야 하는 두 단계를 하나로 합쳐, 결제 프로세스를 단순화합니다.

가맹점은 **인증 요청 시 승인까지 처리**된 후에 승인 응답을 받게 되므로, 복잡한 구현 없이 빠른 결제 처리가 가능합니다.

하지만, 이 방식을 선택할 때는 **몇 가지 중요한 고려사항**이 있습니다.

> **중요한 고려사항**

- **가맹점의 네트워크 상태**
    - 가맹점의 트래픽이 증가하여 네트워크 상태가 불안정한 경우, 나이스페이먼츠로부터의 응답을 받지 못할 가능성이 있습니다.
    - 이를 방지하기 위해 추가적인 검증 및 확인 절차가 필요할 수 있습니다.

- **웹훅의 필수성**
    - 웹훅은 1 Transaction 방식에서 중요한 역할을 합니다.
    - 웹훅을 통해 나이스페이먼츠로부터의 응답을 안정적으로 받을 수 있으며, 데이터의 일관성도 확보합니다.

- **결제 검증의 필수성**
    - 1 Transaction 방식에서도 결제 검증은 필수입니다.
    - 나이스페이먼츠가 모든 과정을 처리하더라도, 가맹점에서의 추가적인 검증 절차를 통해 결제의 안전성을 더욱 강화할 수 있습니다.

**1 Transaction 방식**은 이러한 측면들이 적절히 처리될 때 가장 효과를 발휘합니다.

올바르게 구현되면, 이 방식은 가맹점이 빠르고 효율적인 결제 처리를 진행할 수 있습니다.

### 결제 흐름

```mermaid
sequenceDiagram
    actor Customer as 고객
    participant Merchant as 가맹점 서버
    participant PayWindow as NICEPAY 결제창
    participant NICEPAY as NICEPAY 서버
    participant CardCo as 카드사/은행

    Customer->>Merchant: 1. 상품 구매 요청
    Merchant->>Customer: 2. 결제 페이지 제공<br/>(AUTHNICE.requestPay 호출)

    Note over Customer,PayWindow: 결제창 호출 파라미터<br/>clientId: R1_xxx (운영) or S1_xxx (샌드박스)<br/>orderId, amount, goodsName, returnUrl

    Customer->>PayWindow: 3. 결제창 오픈
    Customer->>PayWindow: 4. 결제 정보 입력<br/>(카드번호, 유효기간 등)

    rect rgb(240, 248, 255)
        Note over PayWindow,CardCo: 🔐 NICEPAY가 인증+승인 일괄 처리
        PayWindow->>NICEPAY: 5. 인증 요청
        NICEPAY->>CardCo: 6. 인증 요청
        CardCo-->>NICEPAY: 7. 인증 결과

        alt 인증 성공
            NICEPAY->>CardCo: 8. 승인 요청 (즉시 실행)
            CardCo-->>NICEPAY: 9. 승인 결과
        end
    end

    alt 성공 (resultCode: 0000)
        NICEPAY->>Merchant: 10. returnUrl로 승인 결과 전달<br/>(tid, orderId, amount, status: paid)
        Merchant->>Merchant: 11. signature 검증<br/>hex(sha256(tid+amount+ediDate+secretKey))
        Merchant->>Customer: 12. 결제 완료 페이지
    else 실패
        NICEPAY->>Merchant: 10. returnUrl로 실패 결과 전달
        Merchant->>Customer: 12. 결제 실패 안내
    end

    Note over Merchant: ⚠️ 주의사항<br/>1. 네트워크 타임아웃 가능성<br/>2. 웹훅 등록 필수 권장<br/>3. 승인금액 검증 API 활용
```

### ⚠️ 주의사항
1. **네트워크 안정성 필수**
   - 가맹점 서버의 네트워크 상태가 불안정하면 응답 수신 실패 가능
   - Read Timeout 발생 시 결제 상태 불명확

2. **웹훅 등록 필수**
   - returnUrl 응답 실패 대비
   - 결제 결과 이중 확인 가능

3. **승인금액 검증 필요**
   - `/v1/check-amount/{tid}` API로 검증
   - 결제 금액 위변조 방지

4. **망취소 기능 활용**
   - 응답 미수신 시 `/v1/payments/netcancel` 사용
   - orderId로 거래 일관성 보장

### API 키 준비

가맹점 테스트 상점의 **Client 승인 & basic 인증**으로 발급 받은 clientId 및 secretKey로 아래 연동을 진행합니다.

### 인증(결제창) 요청

- [1 Transaction 인증 요청 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-client.md#%EA%B2%B0%EC%A0%9C%EC%B0%BD-client-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8)

> **결제창 JS SDK 삽입**

```html

<script src="https://pay.nicepay.co.kr/v1/js/"></script> // (1)
```

- (1): `https://pay.nicepay.co.kr/v1/js/`
    - 가맹점이 결제창을 일관되고 효율적으로 사용할 수 있도록 정의한 JS SDK

> **결제창 JS 호출 코드**

```html

<script src="https://pay.nicepay.co.kr/v1/js/"></script>
<script>
    function serverAuth() {
        AUTHNICE.requestPay({                               // (1) 나이스페이먼츠 결제창 호출 함수
            clientId: 'R1_xxx',                             // (2) 가맹점 운영환경 1Transaction(Client 승인 & basic 인증)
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
- (2): `clientId: 'R1_xxx'`
    - 가맹점 테스트 상점의 key 정보에서 발급 받은 clientId
- (3): `method: 'card'`
    - 고객이 선택한 결제 수단
    - [운영환경에서 제공하는 인증 결제창 결제수단](https://github.com/nicepayments/nicepay-manual/wiki/%EC%9A%B4%EC%98%81-%EA%B2%B0%EC%A0%9C%EC%B0%BD)
- (4): `orderId: 'your-unique-orderid'`
    - 가맹점 고유 주문정보
    - 나이스페이먼츠에서 가맹점이 요청한 결제 요청이 중복처리가 되지 않도록 검증
- (5): `amount: 1004`
    - 결제 금액
    - 가맹점에서 판매하는 상품 금액
- (6): `returnUrl: 'http://localhost:4567/serverAuth'`
    - 가맹점에서 인증에 대한 응답 결과를 반환 받을 URL
    - [2 Transaction 인증 응답 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EC%9D%91%EB%8B%B5-%EB%AA%85%EC%84%B8-server-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8)

> **인증 요청에 대한 F&Q**

<details>
    <summary>Q1. [P006]. clientId가 유효하지 않습니다.(GID 획득 실패)</summary>
    <div>
        A. 운영 서비스에 <strong>샌드박스 ClientId를 입력하지 않았는지 확인</strong>이 필요합니다. <br/> 운영 clientId는 <strong>R1_</strong> or <strong>R2_</strong> 으로 시작합니다.
    </div>
</details>

---

### 승인 응답

- [1 Transaction 승인 응답](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-client.md#%EC%9D%91%EB%8B%B5-%EB%AA%85%EC%84%B8-client-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8)

> **승인 응답에 대한 설명**

승인 응답은 결제 과정 중에서 고객의 카드사에 의해 특정 금액의 결제가 허가되었음을 나타내는 메시지입니다.

가맹점은 실시간(인증 요청 시의 returnUrl)으로 결과를 확인 할 수도 있고, 동시에 결제수단에 대한 웹훅 URL을 등록하였을 경우, 웹훅을 통해 결제통보를 서버로 전달받을 수 있습니다.

웹훅을 통해 결제통보를 받는 경우 가맹점은 결제결과에 대한 추가적인 검증을 진행할 수 있습니다.

> **운영 승인 응답 데이터**

```json
{
  "resultCode": "0000",
  "resultMsg": "정상 처리되었습니다.",
  "tid": "{{tid}}",
  "cancelledTid": null,
  "orderId": "{{unique_orderId}",
  "ediDate": "2023-08-14T17:07:28.021+0900",
  "signature": "{{hex(sha256(tid + amount + ediDate+ SecretKey))}}",
  "status": "paid",
  "paidAt": "2023-08-14T17:07:27.000+0900",
  "failedAt": "0",
  "cancelledAt": "0",
  "payMethod": "card",
  "amount": 1004,
  "balanceAmt": 1004,
  "goodsName": "상품명",
  "mallReserved": null,
  "useEscrow": false,
  "currency": "KRW",
  "channel": "pc",
  "approveNo": "000000",
  "buyerName": null,
  "buyerTel": null,
  "buyerEmail": null,
  "receiptUrl": "https://npg.nicepay.co.kr/issue/IssueLoader.do?type=0&innerWin=Y&TID={{tid}}",
  "mallUserId": null,
  "issuedCashReceipt": false,
  "coupon": null,
  "card": {
    "cardCode": "{{카드사코드}}",
    "cardName": "{{카드사}}",
    "cardNum": "{{신용카드 번호}}", // PCI-DSS 앞 6자리, 뒤 4자리 외 마스킹 처리
    "cardQuota": 0,
    "isInterestFree": false,
    "cardType": "credit",
    "canPartCancel": true,
    "acquCardCode": "{{매입사 코드}}",
    "acquCardName": "{{매입사 명}}"
  },
  "vbank": null,
  "bank": null,
  "cellphone": null,
  "cancels": null,
  "cashReceipts": null,
  "messageSource": "nicepay"
}
```