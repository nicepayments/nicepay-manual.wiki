# 정기결제 연동

## 정기결제 서비스 연동

### 빌키 발급

- [빌키 발급 API 요청 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EC%9A%94%EC%B2%AD-%EB%AA%85%EC%84%B8-body)

가맹점은 정기결제 서비스를 고객에게 제공하기 위해 빌키 발급 API를 사용하여야 합니다.

동일한 결제수단으로 다수의 빌키를 발급 받을 수 있습니다.

빌키 발급 API를 사용하기 위해서는 사전에 고객의 결제정보를 받아 encData 값을 만들어 보내야 합니다.

개인정보보호법에 따라 고객의 개인정보 및 결제 정보가 저장되고 재사용됨을 고객에게 명확히 알려야 합니다.

- [약관 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-terms.md)

```bash
curl -X POST 'https://api.nicepay.co.kr/v1/subscribe/regist'         # (1) 빌키발급을 위한 endpoint
-H 'Content-Type: application/json' 
-H 'Authorization: Basic ZWVjOGQzNTA4Y2IwNDI1ZGI5NTViMzBiZjM5...' 
-D '{
	"encData":"{암호화된 결제정보 데이터}"                           # (2) 결제정보 암호화 AES128 or AES256
	, "orderId":"{상점 거래 고유번호}"                               # (3) 결제 요청이 중복으로 발생하지 않도록 가맹점에서 생성하는 유니크한 ID
	, "encMode":"{null or A2}" # null: AES128, A2: AES256            # (4) 암호화 모드 (null: AES128, A2: AES256)
}'
```

- (1): `curl -X POST 'https://api.nicepay.co.kr/v1/subscribe/regist'`
    - 빌키 발급을 위한 endpoint

- (2): `"encData":"{암호화된 결제정보 데이터}"`
    - 고객의 결제정보를 AES128, AES256 알고리즘 방식으로 암호화한 데이터
    - encMode 값이 null로 빈 값을 보내는 경우 AES128로 암호화 해야하고, encMode의 값을 A2로 설정했다면 encData는 AES256 알고리즘으로 암호화
    - [encData 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#encdata-%ED%95%84%EB%93%9C-%EC%83%81%EC%84%B8)

- (3): `orderId":"{상점 거래 고유번호}"`
    - 가맹점의 요청이 중복처리 되지 않도록, 가맹점은 unique한 ID 값을 설정
    - 나이스페이먼츠는 가맹점의 API 요청시 orderId의 중복을 검증하여 동일한 요청정보가 여러 차례 발생하지 않도록 함

- (4): `"encMode":"{null or A2}"`
  - 암호화 알고리즘을 사용하여 만든 encData로 빌키 발급을 요청하려고 할 때, 나이스페이먼츠에 encData를 어떤 방식으로 만들었는지를 전달하는 필드 값
  - encMode 필드의 값을 설정하지 않는 경우, 나이스페이먼츠는 AES128 알고리즘 방식이라 판단하고 검증하고, A2로 설정하는 경우 AES256 알고리즘 방식이라 판단하고 검증

- [빌키 발급 API 응답 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#응답-명세-body)

```bash
{
  "resultCode": "0000",
  "resultMsg": "정상 처리되었습니다.",
  "tid": "{나이스페이먼츠가 발급한 빌키 발급에 대한 TransactionId}",
  "orderId": "{가맹점 주문 고유 식별자}",
  "bid": "BIKY{나이스페이먼츠가 발급한 빌키}",                       # (1) 빌키 발급 성공시 발급된 빌키(해당 키를 통해 빌키 승인 요청이 가능합니다.)
  "authDate": "2023-12-26T00:00:00.000+0900",
  "cardCode": "06",
  "cardName": "[신한]",
  "messageSource": "nicepay"
}
```

- (1): `"bid": BIKY{나이스페이먼츠가 발급한 빌키}`
  - 정상적인 빌키 발급 요청에 대한 응답으로 나이스페이먼츠가 발급한 빌키
  - 해당 빌키를 통해 정기적인 [빌키승인 요청](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키승인)으로 정기결제 서비스 구현이 가능합니다.

---

#### encData 구현 방식 (AES128, AES256)

- [encData 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#encdata-%ED%95%84%EB%93%9C-%EC%83%81%EC%84%B8)

**encData**의 구성요소는 **카드번호**, **유효기간**(YY, MM), **생년월일 / 사업자번호**, **카드 비밀번호**로 구성되어 있습니다.

기본 값으로 모든 필드를 사용해야하며 일부 계약조건에 따라 달라질 수 있습니다.

- **encData 필드 암호화 예시 (AES-128)**
    - secretKey를 암호키로 사용

```bash
- 평문  : cardNo=1234567890123456&expYear=25&expMonth=12&idNo=800101&cardPw=12
- 암호키 : 2dcc2a0d63bf4694 (SecretKey 앞16자리)
- 암호화결과 : `2127975b6d82c36136ba8197a997a994f6c086ff75a6d35e514c54a1e686545e60b76f11bec706de1082e43dd74ae5c5f0709dc1eca6c3cd20e1c0e9e9b7a85c6505461c91c865d82072e41ba5284bd7`
```

- **encData 필드 암호화 예시 (AES-256)**
    - secretKey를 암호키로 사용
    - secretKey의 앞 16자리를 IV 값으로 사용

```bash
- 평문 : cardNo=1234567890123456&expYear=25&expMonth=12&idNo=800101&cardPw=12
- 암호키 : 2dcc2a0d63bf469490bb19a201be3735
- IV  : 2dcc2a0d63bf4694 (SecretKey 앞16자리)
- 암호화결과 : `6ecfe97e521bc67c3053d74a9dbdba53033d343fc9e8e38e730964b22ef2e4a59607171b00a9da977141b3f79fffa1e80a16c08bc58666b479f554a966a363414347e62f2621f8df220c7a4a545592d0`
```

> **빌키 발급 API 대한 F&Q**

<details>
    <summary>Q1. PKCS7 전자서명 검증 실패</summary>
    <div>
        A. 결제정보를 암호화 하기 위한 알고리즘이 잘못되었음을 나타냅니다.
    </div>
</details>

---

### 빌키 승인

- [빌키 승인 API 요청 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키승인)

빌키 승인은 정기 결제 서비스를 구축하기 위해 실제 승인 요청하는 과정의 API 입니다.

[빌키 발급](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-발급)을 통해 발급 받은 BID를 통해 빌키 승인을 요청합니다.

```bash
curl --request POST --url 'https://api.nicepay.co.kr/v1/subscribe/{bid}/payments'   # (1) 빌키 승인을 위한 endpoint
--header 'Content-Type: application/json' 
--header 'Authorization: Basic ZWVjOGQzNTA4Y2IwNDI1ZGI5NTViMzBi...' 
--data '{
	"orderId":"{가맹점의 API 요청 식별자}"                                           # (2) 가맹점에서 빌키 승인 요청을 위한 고유 요청 식별자
	,"amount":1004
	,"goodsName":"정기결제 상품"
	,"cardQuota":0                                                                   # (3) 할부개월수 (0: 일시불, 01~12: 개월수)
	,"useShopInterest":false                                                         # (4) 상점 분담 무이자 설정 여부 (true: 무이자 , false: 유이자)
}'
```

- (1): `curl --request POST --url 'https://api.nicepay.co.kr/v1/subscribe/{bid}/payments'`
    - 빌키 승인을 위한 endpoint
    - {bid}는 [빌키 발급 API](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-발급)를 통해 발급 받은 BID 값으로 대체

- (2): `"orderId":"{가맹점의 API 요청 식별자}"`
    - 가맹점에서 빌키 승인 요청을 위한 고유 요청 식별자
    - 요청 데이터의 정합성을 검증 하기 위한 SignData를 생성하기 위한 필수 요소

- (3): `"cardQuota":0`
    - 할부개월수 (0: 일시불, 01~12: 개월수)

- (4): `"useShopInterest":false`
    - 상점 분담 무이자 설정 여부 (true: 무이자 , false: 유이자)

- [빌키 승인 응답](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#응답-명세-body-1)

빌키 승인 응답은 신용카드 결제 처리에 대한 결과를 나타냅니다.

```bash
{
  "resultCode": "0000",
  "resultMsg": "정상 처리되었습니다.",
  "tid": "{나이스페이먼츠가 발급한 빌키 승인에 대한 TransactionId}",                  # (1) 빌키 승인 성공시 발급된 TransactionId
  "cancelledTid": null,
  "orderId": "{가맹점의 API 요청 식별자}",                                            # (2) 가맹점에서 빌키 승인 요청을 위한 고유 요청 식별자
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
  "card": {                                                                            # (3) 카드 정보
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
  "orderId":"{가맹점의 API 요청 식별자}",                                                                     # (2) 가맹점에서 빌키삭제 요청을 위한 고유 요청 식별자 (signData 생성을 위해 필수 값)
  "returnCharSet":"UTF-8"
}'
```

- (1): `curl --request POST --url 'https://api.nicepay.co.kr/v1/subscribe/BIKY{나이스페이먼츠가 발급한 빌키}/expire'`
  - 빌키 삭제를 위한 endpoint
  - {bid}는 [빌키 발급 API](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-발급)를 통해 발급 받은 BID 값으로 대체

- (2): `"orderId":"{가맹점의 API 요청 식별자}"`
  - 가맹점에서 빌키 승인 요청을 위한 고유 요청 식별자
  - 요청 데이터의 정합성을 검증 하기 위한 SignData를 생성하기 위한 필수 요소

- [빌키 삭제 API 응답 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#응답-명세-body-2)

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
