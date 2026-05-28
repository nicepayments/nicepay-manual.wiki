# 망취소 API

[요청 명세](#요청-명세) | [응답 명세](#응답-명세)

> 네트워크 오류나 타임아웃으로 승인 결과가 불확실해진 거래를 강제 취소하는 API입니다.

<br>

## 왜 필요한가?

승인 API 호출 후 네트워크 순단 또는 `HTTP client`의 `read-timeout`이 발생하면 결제가 실제로 완료됐는지 알 수 없는 상태가 됩니다.
이 상태를 방치하면 고객은 결제가 안 됐다고 생각하지만 실제로는 청구된 상황이 발생할 수 있습니다.
**망취소 API는 이런 불확실한 거래를 `orderId`로 취소**하여 데이터 미매칭 문제를 해소합니다.

> **⚠️ 주의사항**
> - **유효기간 1시간**: 승인 요청 후 1시간이 지난 거래는 망취소가 실패합니다.
> - **용도 한정**: 승인 요청 및 응답 수신에 실패한 경우에만 사용하세요. 일반 취소는 [취소·환불 API](https://github.com/nicepayments/nicepay-manual/blob/main/api/cancel.md#취소환불)를 사용하세요.

<br>

## 연동 모델별 망취소 발생 시점

### 결제창 (2 Transaction - Server 승인 모델)

가맹점 서버가 `/v1/payments/{tid}` 승인 API를 호출하는 구간에서 타임아웃이 발생한 경우.

```
인증 성공 (returnUrl 수신)
  → 가맹점 서버가 승인 API 호출
  → ⚠️ read-timeout 발생 → 결과 불확실
  → 망취소 API 호출 (orderId로)
```

### 결제창 (1 Transaction - Client 승인 모델)

NICEPAY가 내부에서 승인까지 처리하지만 `returnUrl`로의 결과 전달이 실패한 경우.

```
NICEPAY 내부 승인 처리
  → returnUrl로 결과 전달 시도
  → ⚠️ 전달 실패 / 타임아웃 → 결과 불확실
  → 웹훅 또는 망취소로 상태 확인
```

> 1 Transaction에서는 웹훅을 먼저 확인한 후, 결제 상태가 여전히 불확실할 때 망취소를 사용하세요.
> → [1 Transaction 웹훅 이중화](https://github.com/nicepayments/nicepay-manual/wiki/webhook-1transaction)

### 빌링 등 Server-side 결제

빌키 승인(`/v1/subscribe/{bid}/payments`) 또는 기타 서버 직접 승인 구간에서 타임아웃이 발생한 경우.

<br>

---

## 요청 명세

```
POST /v1/payments/netcancel HTTP/1.1
Host: api.nicepay.co.kr
Authorization: Basic <credentials> or Bearer <token>
Content-type: application/json;charset=utf-8
```

| Parameter     | Type    | 필수 | Byte | 설명 |
|:-------------:|:-------:|:----:|:----:|:-----|
| orderId       | String  | O    | 64   | 취소할 상점 거래 고유번호<br>orderId가 unique한 경우에만 정상 처리됩니다 |
| mallReserved  | String  |      | 500  | 상점 정보 전달용 예비필드 |
| ediDate       | String  |      | -    | 전문생성일시 (ISO 8601 형식) |
| signData      | String  |      | 256  | 위변조 검증 Data<br>생성규칙: hex(sha256(orderId + ediDate + SecretKey)) |
| returnCharSet | String  |      | 10   | 응답파라미터 인코딩 방식<br>utf-8(Default) / euc-kr |

<br>

### 샘플 요청

```bash
curl -X POST 'https://api.nicepay.co.kr/v1/payments/netcancel' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Basic <credentials>' \
  -d '{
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
| cancelledAt       | String  | O    | -    | 결제취소시점 (ISO 8601), 미취소 시 0 |
| payMethod         | String  | O    | 10   | 결제수단<br>card / vbank / bank / cellphone / naverpay / kakaopay / samsungpay |
| amount            | Integer | O    | 12   | 결제 금액 |
| balanceAmt        | Integer | O    | 12   | 취소 가능 잔액 |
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

<br>

---

## 관련 문서

- [인증 & 승인 개념 이해하기](https://github.com/nicepayments/nicepay-manual/wiki/concept_auth_and_approve)
- [2 Transaction 승인 API](https://github.com/nicepayments/nicepay-manual/wiki/api-payment-window-approval)
- [1 Transaction 웹훅 이중화](https://github.com/nicepayments/nicepay-manual/wiki/webhook-1transaction)
- [승인금액 검증 API](https://github.com/nicepayments/nicepay-manual/wiki/api-check-amount)
