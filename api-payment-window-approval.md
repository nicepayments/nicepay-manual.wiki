# 결제창 승인 명세 (Server 승인 모델)

[승인 요청 명세](#승인-요청-명세) | [승인 응답 명세](#승인-응답-명세)

<br>

## 승인 요청 명세

```
POST /v1/payments/{tid} HTTP/1.1
Host: api.nicepay.co.kr
Authorization: Basic <credentials> or Bearer <token>
Content-type: application/json;charset=utf-8
```

| Parameter     | Type    | 필수 | Byte | 설명 |
|:-------------:|:-------:|:----:|:----:|:-----|
| amount        | Integer | O    | 12   | 결제금액 |
| ediDate       | String  |      | -    | 전문생성일시 (ISO 8601 형식) |
| signData      | String  |      | 256  | 위변조 검증 Data<br>생성규칙: hex(sha256(tid + amount + ediDate + SecretKey)) |
| returnCharSet | String  |      | 10   | 응답파라미터 인코딩 방식<br>utf-8(Default) / euc-kr |

> **중요**: 승인 API 호출 시 read-timeout이 발생하면 망취소를 진행하세요.

<br>

---

## 승인 응답 명세

### 공통

```
Content-type: application/json
```

| Parameter         | Type    | 필수 | Byte | 설명 |
|:-----------------:|:-------:|:----:|:----:|:-----|
| resultCode        | String  | O    | 4    | 결제결과코드<br>0000: 성공 / 그외 실패 |
| resultMsg         | String  | O    | 100  | 결제결과메시지 |
| tid               | String  | O    | 30   | 결제 승인 키 |
| cancelledTid      | String  |      | 30   | 취소 거래 키<br>부분취소시 tid와 다른 값 응답, 취소 요청건에 한하여 응답 |
| orderId           | String  | O    | 64   | 상점 거래 고유번호 |
| ediDate           | String  |      | -    | 응답전문생성일시 ISO 8601 형식 |
| signature         | String  |      | 256  | 위변조 검증 데이터<br>생성규칙: hex(sha256(tid + amount + ediDate + SecretKey)) |
| status            | String  | O    | 20   | 결제 처리상태<br>paid / ready / failed / cancelled / partialCancelled / expired |
| paidAt            | String  | O    | -    | 결제완료시점 ISO 8601 형식, 결제완료가 아닐 경우 0 |
| failedAt          | String  | O    | -    | 결제실패시점 ISO 8601 형식, 결제실패가 아닐 경우 0 |
| cancelledAt       | String  | O    | -    | 결제취소시점 ISO 8601 형식, 취소가 아닐 경우 0 |
| payMethod         | String  | O    | 10   | 결제수단<br>card / vbank / naverpay / kakaopay / payco / ssgpay / samsungpay |
| amount            | Integer | O    | 12   | 결제 금액 |
| balanceAmt        | Integer | O    | 12   | 취소 가능 잔액 |
| goodsName         | String  | O    | 40   | 상품명 |
| mallReserved      | String  |      | 500  | 상점 정보 전달용 예비필드 |
| useEscrow         | Boolean | O    | -    | 에스크로 거래 여부 |
| currency          | String  | O    | 3    | 결제승인화폐단위 (KRW / USD / CNY) |
| channel           | String  |      | 10   | pc / mobile |
| approveNo         | String  |      | 30   | 제휴사 승인 번호 (신용카드, 계좌이체, 휴대폰) |
| buyerName         | String  |      | 30   | 구매자 명 |
| buyerTel          | String  |      | 40   | 구매자 전화번호 |
| buyerEmail        | String  |      | 60   | 구매자 이메일 |
| issuedCashReceipt | Boolean |      | -    | 현금영수증 발급여부 |
| receiptUrl        | String  |      | 200  | 매출전표 확인 URL |
| mallUserId        | String  |      | 20   | 상점에서 관리하는 사용자 아이디 |

<br>

### 할인정보 (Object, nullable)

| Parameter |           | Type    | 필수 | Byte | 설명 |
|:---------:|:---------:|:-------:|:----:|:----:|:-----|
| coupon    |           | Object  |      | -    | 즉시할인 프로모션 정보 |
|           | couponAmt | Integer |      | 12   | 즉시할인 적용된 금액 |

<br>

### 카드 (Object, nullable)

| Parameter |                | Type    | 필수 | Byte | 설명 |
|:---------:|:--------------:|:-------:|:----:|:----:|:-----|
| card      |                | Object  |      |      | 신용카드 정보 |
|           | cardCode       | String  | O    | 3    | 신용카드사별 코드 |
|           | cardName       | String  | O    | 20   | 결제 카드사 이름 (예: 비씨) |
|           | cardNum        | String  |      | 20   | 카드번호 (앞 6자 마지막 4자 제외 마스킹)<br>카카오머니/네이버포인트/페이코포인트 전액결제 거래인 경우 null |
|           | cardQuota      | String  | O    | 3    | 할부개월 (0:일시불, 2:2개월, 3:3개월 …) |
|           | isInterestFree | Boolean | O    | -    | 상점분담무이자 여부 |
|           | cardType       | String  |      | 1    | 카드 구분 (credit:신용, check:체크) |
|           | canPartCancel  | String  | O    | -    | 부분취소 가능 여부 |
|           | acquCardCode   | String  | O    | 3    | 매입카드사코드 |
|           | acquCardName   | String  | O    | 100  | 매입카드사명 |

<br>

### 현금영수증 (Array, nullable)

| Parameter    |             | Type    | 필수 | Byte | 설명 |
|:------------:|:-----------:|:-------:|:----:|:----:|:-----|
| cashReceipts |             | Array   |      |      | 현금영수증 발급정보<br>NaverPay-포인트, 가상계좌 입금건에서 제공<br>부분취소시 2건 이상 존재 가능 |
|              | receiptTid  | String  | O    | 30   | 현금영수증 TID |
|              | orgTid      | String  | O    | 30   | 연관된 원 승인/취소 거래 TID |
|              | status      | String  | O    | 20   | 발급진행 상태<br>issued / issueFailed / cancelled / cancelFailed 등 |
|              | amount      | Integer | O    | 12   | 현금영수증 발행 총금액 |
|              | taxFreeAmt  | Integer | O    | 12   | 면세금액 |
|              | receiptType | String  | O    | 20   | individual: 개인 소득공제용 / company: 사업자 지출증빙용 |
|              | issueNo     | String  | O    | 30   | 현금영수증 국세청 발행번호 |
|              | receiptUrl  | String  | O    | 200  | 현금영수증 매출전표 확인 URL |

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
