# 승인금액 검증 API

[요청 명세](#요청-명세) | [응답 명세](#응답-명세) | [금액 불일치 처리](#금액-불일치-처리)

> 1 Transaction(Client 승인 모델) 결제 후, 승인된 금액이 요청 금액과 일치하는지 검증하는 API입니다.

<br>

## 왜 필요한가?

1 Transaction 방식에서는 NICEPAY가 인증과 승인을 내부적으로 처리한 뒤 결과를 `returnUrl`로 전달합니다.
이 과정에서 네트워크 구간 또는 클라이언트 측에서 금액이 위변조될 위험이 있으므로,
**승인금액 검증 API로 실제 청구된 금액을 반드시 서버에서 재확인**해야 합니다.

> **⚠️ 필수 검증**: 1 Transaction(Client 승인 모델) 결제창은 승인금액 검증이 필수입니다.
> 검증을 생략하여 발생하는 금액 차이 문제의 책임은 가맹점에 있습니다.

지원 결제수단: 신용카드, 간편결제, 계좌이체 (가상계좌 제외)

<br>

---

## 요청 명세

```
POST /v1/check-amount/{tid} HTTP/1.1
Host: api.nicepay.co.kr
Authorization: Basic <credentials> or Bearer <token>
Content-type: application/json;charset=utf-8
```

| Parameter     | Type    | 필수 | Byte | 설명 |
|:-------------:|:-------:|:----:|:----:|:-----|
| amount        | Integer | O    | 12   | 검증할 결제금액 |
| ediDate       | String  |      | -    | 전문생성일시 (ISO 8601 형식) |
| signData      | String  |      | 256  | 위변조 검증 Data<br>생성규칙: hex(sha256(tid + amount + ediDate + SecretKey)) |
| returnCharSet | String  |      | 10   | 응답파라미터 인코딩 방식<br>utf-8(Default) / euc-kr |

<br>

### 샘플 요청

```bash
curl -X POST 'https://api.nicepay.co.kr/v1/check-amount/{tid}' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Basic <credentials>' \
  -d '{
    "amount": 10000
  }'
```

<br>

---

## 응답 명세

```
Content-type: application/json
```

| Parameter  | Type    | 필수 | Byte | 설명 |
|:----------:|:-------:|:----:|:----:|:-----|
| resultCode | String  | O    | 4    | 결과코드<br>0000: 성공 / 그외 실패 |
| resultMsg  | String  | O    | 100  | 결과메시지 |
| ediDate    | String  |      | -    | 응답전문생성일시 (ISO 8601 형식) |
| signature  | String  | O    | 256  | 위변조 검증 데이터<br>생성규칙: hex(sha256(tid + ediDate + SecretKey))<br>데이터 유효성 검증을 위해 가맹점에서 비교 로직 구현 권고 |
| isValid    | Boolean | O    | -    | 결제금액 일치 여부<br>true: 일치 / false: 불일치 |
| tid        | String  | O    | 30   | 검증에 사용된 NICEPAY 거래키 (요청 URI의 tid와 동일) |

<br>

---

## 금액 불일치 처리

응답이 `resultCode=0000` 이면서 `isValid=false`인 경우, 금액이 위변조된 것입니다.
이 때는 반드시 해당 거래를 취소해야 합니다.

```
resultCode=0000 & isValid=false → 금액 위변조 → 즉시 취소 API 호출
```

- [취소 API 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/cancel.md#취소환불)
- [망취소 API 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/cancel.md#망취소) (네트워크 타임아웃 시)

<br>

---

## 관련 문서

- [1 Transaction 연동 (샌드박스)](https://github.com/nicepayments/nicepay-manual/wiki/sandbox-1transaction)
- [1 Transaction 연동 (운영)](https://github.com/nicepayments/nicepay-manual/wiki/real-1transaction)
- [1 Transaction 웹훅 이중화](https://github.com/nicepayments/nicepay-manual/wiki/webhook-1transaction)
- [인증 & 승인 개념 이해하기](https://github.com/nicepayments/nicepay-manual/wiki/concept_auth_and_approve)
