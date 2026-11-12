# 정기결제 연동

## 정기결제 서비스 연동

나이스페이먼츠 for StartUp 서비스는 가맹점의 정기결제 서비스를 위해 빌키 승인, 빌키 삭제 API를 제공하고 있습니다. 빌키 발급은 추후 빌링 결제창 연동 방식으로 개발할 예정입니다.

1. [빌키 발급](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-발급) 
2. [빌키 승인](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-승인)
3. [빌키 삭제](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-삭제)


### 빌키 발급

> 빌키 발급은 추후 빌링 결제창 연동 방식으로 개발할 예정입니다.

---

### 빌키 승인

- [빌키 승인 API 요청 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키승인)

빌키 승인은 정기 결제 서비스를 구축하기 위해 실제 승인 요청하는 과정의 API 입니다.

[빌키 발급](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-발급)을 통해 발급 받은 BID를 통해 빌키 승인을 요청합니다.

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
    - {bid}는 [빌키 발급](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-발급)를 통해 발급 받은 BID 값으로 대체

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
  - {bid}는 [빌키 발급](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-발급)를 통해 발급 받은 BID 값으로 대체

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
