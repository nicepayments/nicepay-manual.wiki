# 거래조회 API

[tid로 조회](#거래조회-tid-활용) | [orderId로 조회](#거래조회-orderid-활용) | [응답 명세](#응답-명세)

> 결제 승인 후 거래 상태를 확인하거나, 승인 결과가 불확실할 때 원본 데이터를 조회하는 API입니다.

<br>

## 언제 사용하나요?

- 승인 API 호출 후 `read-timeout`이 발생해 [망취소](https://github.com/nicepayments/nicepay-manual/wiki/api-net-cancel)나 취소 여부를 판단해야 할 때
- 특정 거래의 데이터 일부가 유실되어 원본 데이터 확인이 필요할 때
- 금액 위변조가 의심될 때 원본 승인 금액을 재확인할 때

<br>

---

## 거래조회 (tid 활용)

```
GET /v1/payments/{tid} HTTP/1.1
Host: api.nicepay.co.kr
Authorization: Basic <credentials> or Bearer <token>
Content-type: application/json;charset=utf-8
```

| Parameter     | Type   | 필수 | Byte | 설명 |
|:-------------:|:------:|:----:|:----:|:-----|
| ediDate       | String |      | -    | 전문생성일시 (ISO 8601 형식) |
| signData      | String |      | 256  | 위변조 검증 Data<br>생성규칙: hex(sha256(tid + ediDate + SecretKey)) |
| returnCharSet | String |      | 10   | 응답파라미터 인코딩 방식<br>utf-8(Default) / euc-kr |

### 샘플 요청

```bash
curl -X GET 'https://api.nicepay.co.kr/v1/payments/{tid}' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Basic <credentials>'
```

<br>

---

## 거래조회 (orderId 활용)

```
GET /v1/payments/find/{orderId} HTTP/1.1
Host: api.nicepay.co.kr
Authorization: Basic <credentials> or Bearer <token>
Content-type: application/json;charset=utf-8
```

| Parameter     | Type   | 필수 | Byte | 설명 |
|:-------------:|:------:|:----:|:----:|:-----|
| orderDate     | String | O    | 8    | 주문일자 (YYYYMMDD) |
| ediDate       | String |      | -    | 전문생성일시 (ISO 8601 형식) |
| signData      | String |      | 256  | 위변조 검증 Data<br>생성규칙: hex(sha256(orderId + ediDate + SecretKey)) |
| returnCharSet | String |      | 10   | 응답파라미터 인코딩 방식<br>utf-8(Default) / euc-kr |

<br>

---

## 응답 명세

```
Content-type: application/json
```

### 공통

| Parameter         | Type    | 필수 | Byte | 설명 |
|:-----------------:|:-------:|:----:|:----:|:-----|
| resultCode        | String  | O    | 4    | 결제결과코드<br>0000: 성공 / 그외 실패 |
| resultMsg         | String  | O    | 100  | 결제결과메시지 |
| tid               | String  | O    | 30   | 결제 승인 키 |
| cancelledTid      | String  |      | 30   | 취소 거래키 (부분취소 시 tid와 다른 값) |
| orderId           | String  | O    | 64   | 상점 거래 고유번호 |
| ediDate           | String  | O    | -    | 응답전문생성일시 (ISO 8601 형식) |
| signature         | String  |      | 256  | 위변조 검증 데이터<br>생성규칙: hex(sha256(tid + amount + ediDate + SecretKey)) |
| status            | String  | O    | 20   | 결제 처리상태<br>paid / ready / failed / cancelled / partialCancelled / expired |
| paidAt            | String  | O    | -    | 결제완료시점 (ISO 8601), 미완료 시 0 |
| failedAt          | String  | O    | -    | 결제실패시점 (ISO 8601), 미실패 시 0 |
| cancelledAt       | String  | O    | -    | 결제취소시점 (ISO 8601), 미취소 시 0 |
| payMethod         | String  | O    | 10   | 결제수단<br>card / vbank / bank / cellphone / naverpay / kakaopay / samsungpay |
| amount            | Integer | O    | 12   | 결제 금액 |
| balanceAmt        | Integer | O    | 12   | 취소 가능 잔액 |
| goodsName         | String  | O    | 40   | 상품명 |
| mallReserved      | String  |      | 500  | 상점 정보 전달용 예비필드 |
| useEscrow         | Boolean | O    | -    | 에스크로 거래 여부 |
| currency          | String  | O    | 3    | 결제승인화폐단위 (KRW / USD / CNY) |
| channel           | String  |      | 10   | pc / mobile |
| approveNo         | String  |      | 30   | 제휴사 승인번호 |
| buyerName         | String  |      | 30   | 구매자 명 |
| buyerTel          | String  |      | 40   | 구매자 전화번호 |
| buyerEmail        | String  |      | 60   | 구매자 이메일 |
| issuedCashReceipt | Boolean |      | -    | 현금영수증 발급여부 |
| receiptUrl        | String  |      | 200  | 매출전표 확인 URL |
| mallUserId        | String  |      | 20   | 상점에서 관리하는 사용자 아이디 |

<br>

### 카드 (Object, nullable)

| Parameter |                | Type    | 필수 | Byte | 설명 |
|:---------:|:--------------:|:-------:|:----:|:----:|:-----|
| card      |                | Object  |      |      | 신용카드 정보 |
|           | cardCode       | String  | O    | 3    | 신용카드사별 코드 |
|           | cardName       | String  | O    | 20   | 결제 카드사 이름 |
|           | cardNum        | String  |      | 20   | 카드번호 (앞 6자 마지막 4자 제외 마스킹) |
|           | cardQuota      | String  | O    | 3    | 할부개월 (0: 일시불) |
|           | isInterestFree | Boolean | O    | -    | 상점분담무이자 여부 |
|           | cardType       | String  |      | 1    | 카드 구분 (credit: 신용, check: 체크) |
|           | canPartCancel  | String  | O    | -    | 부분취소 가능 여부 |
|           | acquCardCode   | String  | O    | 3    | 매입카드사코드 |
|           | acquCardName   | String  | O    | 100  | 매입카드사명 |

<br>

### 계좌이체 (Object, nullable)

| Parameter |          | Type   | 필수 | Byte | 설명 |
|:---------:|:--------:|:------:|:----:|:----:|:-----|
| bank      |          | Object |      |      | 은행 정보 |
|           | bankCode | String | O    | 3    | 결제은행코드 ([은행코드 참조](https://github.com/nicepayments/nicepay-manual/wiki/code#은행코드)) |
|           | bankName | String | O    | 20   | 결제은행명 (euc-kr) |

<br>

### 가상계좌 (Object, nullable)

| Parameter |              | Type   | 필수 | Byte | 설명 |
|:---------:|:------------:|:------:|:----:|:----:|:-----|
| vbank     |              | Object |      |      | 가상계좌 정보 |
|           | vbankCode    | String | O    | 3    | 입금받을 가상계좌 은행코드 |
|           | vbankName    | String | O    | 20   | 입금받을 가상계좌 은행명 |
|           | vbankNumber  | String | O    | 20   | 입금받을 가상계좌 번호 |
|           | vbankExpDate | String | O    | -    | 가상계좌 입금 만료일 (ISO 8601) |
|           | vbankHolder  | String | O    | 40   | 입금받을 가상계좌 예금주명 |

<br>

### 취소내역 (Array, nullable)

| Parameter |             | Type    | 필수 | Byte | 설명 |
|:---------:|:-----------:|:-------:|:----:|:----:|:-----|
| cancels   |             | Array   |      |      | 취소/부분취소 내역 |
|           | tid         | String  | O    | 30   | 승인 취소 거래번호 |
|           | amount      | Integer | O    | 12   | 취소금액 |
|           | cancelledAt | String  | O    | -    | 취소된 시각 (ISO 8601) |
|           | reason      | String  | O    | 100  | 취소사유 |
|           | receiptUrl  | String  | O    | 200  | 취소 매출전표 확인 URL |
|           | couponAmt   | Integer |      | 12   | 쿠폰 취소금액 |

<br>

---

## 관련 문서

- [망취소 API](https://github.com/nicepayments/nicepay-manual/wiki/api-net-cancel)
- [취소·환불 API](https://github.com/nicepayments/nicepay-manual/wiki/api-cancel)
- [승인금액 검증 API](https://github.com/nicepayments/nicepay-manual/wiki/api-check-amount)
