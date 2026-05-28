# 취소·환불 API

[요청 명세](#요청-명세) | [응답 명세](#응답-명세)

> 승인 완료된 거래를 전액 또는 부분 취소하는 API입니다. 가상계좌 환불 시 환불 계좌 정보를 추가로 전달합니다.

<br>

## 결제수단별 취소·환불 가능 범위

| 결제수단              | 전체취소 | 부분취소 | 전체환불 | 부분환불 | 취소 가능 기간       |
|-----------------------|:--------:|:--------:|:--------:|:--------:|----------------------|
| 카드결제              | O        | O        |          |          | 1년 내               |
| 가상계좌 (발급 후)    | O        |          |          |          | 입금 만료 전         |
| 가상계좌 (입금 후)    |          |          | O        | O        | 180일                |
| 현금영수증            | O        | O        |          |          | 발급 당해 연도       |
| 에스크로 (배송등록 전)| O        |          |          |          | -                    |
| 에스크로 (배송등록 후)| O        |          |          |          | -                    |
| 에스크로 (구매결정 후)| 불가     | 불가     | 불가     | 불가     | -                    |
| 에스크로 (구매거절 후)| O        |          | O        |          | -                    |

> **⚠️ 주의사항**
> - 가상계좌 환불은 영업일 D+1 17:00 기준으로 처리됩니다.
> - 정산 잔액 부족으로 취소가 불가한 경우 1:1 문의를 통해 처리하세요.
> - 네트워크 타임아웃으로 승인 결과가 불확실한 경우에는 [망취소 API](https://github.com/nicepayments/nicepay-manual/wiki/api-net-cancel)를 사용하세요.

<br>

---

## 요청 명세

```
POST /v1/payments/{tid}/cancel HTTP/1.1
Host: api.nicepay.co.kr
Authorization: Basic <credentials> or Bearer <token>
Content-type: application/json;charset=utf-8
```

| Parameter      | Type    | 필수 | Byte | 설명 |
|:--------------:|:-------:|:----:|:----:|:-----|
| reason         | String  | O    | 100  | 취소사유 |
| orderId        | String  | O    | 64   | 상점 거래 고유번호<br>부분취소 시 동일 orderId로 재호출 불가 |
| cancelAmt      | Integer |      | 12   | 부분취소 요청금액<br>누락 시 전액취소 |
| mallReserved   | String  |      | 500  | 상점 정보 전달용 예비필드 |
| ediDate        | String  |      | -    | 전문생성일시 (ISO 8601 형식) |
| signData       | String  |      | 256  | 위변조 검증 Data<br>생성규칙: hex(sha256(tid + ediDate + SecretKey)) |
| returnCharSet  | String  |      | 10   | 응답파라미터 인코딩 방식<br>utf-8(Default) / euc-kr |
| taxFreeAmt     | Integer |      | 12   | 취소금액 중 면세공급가액 |
| refundAccount  | String  |      | 16   | 환불계좌번호 (가상계좌 환불 시) |
| refundBankCode | String  |      | 3    | 환불계좌 은행코드 (가상계좌 환불 시) |
| refundHolder   | String  |      | 10   | 환불계좌 예금주명 (가상계좌 환불 시) |

<br>

### 샘플 요청

```bash
curl -X POST 'https://api.nicepay.co.kr/v1/payments/{tid}/cancel' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Basic <credentials>' \
  -d '{
    "reason": "고객 요청 취소",
    "orderId": "your-order-id"
  }'
```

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
| tid               | String  | O    | 30   | 원거래 NICEPAY 거래키 |
| cancelledTid      | String  |      | 30   | 취소 거래키 (부분취소 시 tid와 다른 값) |
| orderId           | String  | O    | 64   | 상점 거래 고유번호 |
| ediDate           | String  | O    | -    | 응답전문생성일시 (ISO 8601 형식) |
| signature         | String  |      | 256  | 위변조 검증 데이터<br>생성규칙: hex(sha256(tid + amount + ediDate + SecretKey)) |
| status            | String  | O    | 20   | 결제 처리상태<br>paid / ready / failed / cancelled / partialCancelled / expired |
| paidAt            | String  | O    | -    | 결제완료시점 (ISO 8601), 미완료 시 0 |
| failedAt          | String  | O    | -    | 결제실패시점 (ISO 8601), 미실패 시 0 |
| cancelledAt       | String  | O    | -    | 결제취소시점 (ISO 8601), 미취소 시 0<br>부분취소인 경우 가장 마지막 취소 시간 |
| payMethod         | String  | O    | 10   | 결제수단<br>card / vbank / bank / cellphone / naverpay / kakaopay / samsungpay |
| amount            | Integer | O    | 12   | 결제 금액 |
| balanceAmt        | Integer | O    | 12   | 취소 가능 잔액 (부분취소 시 잔여금액) |
| goodsName         | String  | O    | 40   | 상품명 |
| mallReserved      | String  |      | 500  | 상점 정보 전달용 예비필드 |
| useEscrow         | Boolean | O    | -    | 에스크로 거래 여부 |
| currency          | String  | O    | 3    | 결제승인화폐단위 (KRW / USD / CNY) |
| channel           | String  |      | 10   | pc / mobile |
| approveNo         | String  |      | 30   | 제휴사 승인번호 (신용카드, 계좌이체, 휴대폰) |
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
|           | cardName       | String  | O    | 20   | 결제 카드사 이름 |
|           | cardNum        | String  |      | 20   | 카드번호 (앞 6자 마지막 4자 제외 마스킹) |
|           | cardQuota      | String  | O    | 3    | 할부개월 (0: 일시불) |
|           | isInterestFree | Boolean | O    | -    | 상점분담무이자 여부 |
|           | cardType       | String  |      | 1    | 카드 구분 (credit: 신용, check: 체크) |
|           | canPartCancel  | String  | O    | -    | 부분취소 가능 여부 |
|           | acquCardCode   | String  | O    | 3    | 매입카드사코드 |
|           | acquCardName   | String  | O    | 100  | 매입카드사명 |

<br>

### 현금영수증 (Array, nullable)

| Parameter    |             | Type    | 필수 | Byte | 설명 |
|:------------:|:-----------:|:-------:|:----:|:----:|:-----|
| cashReceipts |             | Array   |      |      | 현금영수증 발급정보<br>NaverPay-포인트, 가상계좌 입금건에서 제공<br>부분취소 시 2건 이상 존재 가능 |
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

- [망취소 API](https://github.com/nicepayments/nicepay-manual/wiki/api-net-cancel) (승인 결과 불확실 시)
- [2 Transaction 승인 API](https://github.com/nicepayments/nicepay-manual/wiki/api-payment-window-approval)
- [인증 & 승인 개념 이해하기](https://github.com/nicepayments/nicepay-manual/wiki/concept_auth_and_approve)
