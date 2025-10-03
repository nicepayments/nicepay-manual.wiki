# 웹훅 테스트

> 실제 결제 플로우로 웹훅 수신을 테스트하고 검증하는 가이드

## 사전 조건

### 필수 확인 사항
- [ ] 웹훅 URL 등록 완료 ([등록 가이드](webhook-management.md) 참고)
- [ ] 웹훅 엔드포인트 서버 실행 중
- [ ] 결제창 연동 완료

### 테스트 환경
| 구분 | 샌드박스 | 운영 |
|------|---------|------|
| ClientId | S1_, S2_ prefix | R1_, R2_ prefix |
| API | sandbox-api.nicepay.co.kr | api.nicepay.co.kr |
| 테스트 카드 | 5465-2100-0000-0003 | 실제 카드 필요 |

---

## 카드 결제 테스트

### 1. 결제 진행
샌드박스 또는 운영 결제창에서 카드 결제를 진행합니다.

**테스트 카드 정보 (샌드박스)**:
- 카드번호: `5465-2100-0000-0003`
- 유효기간: `25/12`
- CVC: `123`

### 2. 웹훅 수신 확인
결제 완료 시 등록한 웹훅 URL로 거래통보가 전송됩니다.

```json
{
  "resultCode": "0000",
  "resultMsg": "정상 처리되었습니다.",
  "tid": "ORD20240115XXXXXXXXXX",
  "orderId": "merchant-order-123",
  "amount": 10000,
  "balanceAmt": 10000,
  "payMethod": "card",
  "status": "paid",
  "paidAt": "2024-01-15T14:30:00+09:00",
  "signature": "abc123def456...",
  "ediDate": "2024-01-15T14:30:01+09:00",
  "card": {
    "cardCode": "06",
    "cardName": "신한",
    "cardNum": "123456******1234",
    "cardQuota": 0,
    "approveNo": "12345678"
  }
}
```

### 3. Signature 검증
위변조 방지를 위해 Signature를 검증합니다.

**검증 공식**:
```
signature = hex(sha256(tid + amount + ediDate + secretKey))
```

**검증 예제** (Node.js):
```javascript
const crypto = require('crypto');

const data = tid + amount + ediDate + secretKey;
const hash = crypto.createHash('sha256').update(data).digest('hex');

if (hash !== signature) {
  console.error('❌ Signature 검증 실패 - 위변조 의심');
}
```

### 체크포인트
- [ ] 웹훅 수신 확인 (`resultMsg`이 "sample"이 아님)
- [ ] tid, orderId, amount 정보 일치
- [ ] Signature 검증 성공
- [ ] `HTTP 200` + `"OK"` 응답 전송

---

## 가상계좌 테스트

### 특징
가상계좌는 **2번의 웹훅**을 받게 됩니다:
1. **발급 통보** (`status: "ready"`) - 가상계좌 채번 완료
2. **입금 통보** (`status: "paid"`) - 실제 입금 완료

### 1차 웹훅: 가상계좌 발급
```json
{
  "resultCode": "0000",
  "tid": "ORD20240115YYYYYYYYYY",
  "orderId": "merchant-order-456",
  "amount": 50000,
  "payMethod": "vbank",
  "status": "ready",
  "vbank": {
    "vbankCode": "004",
    "vbankName": "KB국민은행",
    "vbankNumber": "12345678901234",
    "vbankExpDate": "2024-01-20T23:59:59+09:00",
    "vbankHolder": "나이스페이먼츠"
  }
}
```

**처리 내용**:
- 가상계좌 정보 저장
- 고객에게 입금 안내

### 2차 웹훅: 입금 완료
```json
{
  "resultCode": "0000",
  "tid": "ORD20240115YYYYYYYYYY",
  "orderId": "merchant-order-456",
  "amount": 50000,
  "payMethod": "vbank",
  "status": "paid",
  "paidAt": "2024-01-16T10:30:00+09:00"
}
```

**처리 내용**:
- 주문 상태 업데이트
- 상품 배송 준비

### 샌드박스 입금 시뮬레이션
실제 입금 없이 테스트하려면 가맹점관리자에서 입금 처리 기능을 사용합니다.

---

## 결제 취소 테스트

### 1. 취소 API 호출
```bash
curl -X POST 'https://api.nicepay.co.kr/v1/payments/{tid}/cancel' \
-H 'Content-type: application/json' \
-H 'Authorization: Basic UjJfeW91cl9jbGllbnRfaWQ6...' \
-d '{
  "orderId": "merchant-order-123",
  "cancelAmt": 10000,
  "reason": "고객 요청"
}'
```

### 2. 취소 웹훅 수신
```json
{
  "resultCode": "0000",
  "tid": "ORD20240115XXXXXXXXXX",
  "cancelledTid": "CANCEL20240115ZZZZZ",
  "orderId": "merchant-order-123",
  "amount": 10000,
  "cancelAmt": 10000,
  "balanceAmt": 0,
  "status": "cancelled",
  "cancelledAt": "2024-01-15T16:00:00+09:00",
  "cancelReason": "고객 요청"
}
```

---

## 로컬 환경 테스트

<details>
<summary>ngrok을 사용한 로컬 테스트</summary>

### ngrok 설치 및 실행
```bash
# macOS
brew install ngrok

# 로컬 서버에 HTTPS 터널 생성
ngrok http 3000
```

### 출력 예시
```
Forwarding https://abc123.ngrok.io -> http://localhost:3000
```

### 웹훅 URL 등록
```bash
curl -X POST 'https://api.nicepay.co.kr/v1/webhook' \
-H 'Authorization: Basic ...' \
-d '{
  "method": "card",
  "url": "https://abc123.ngrok.io/webhook/nicepay"
}'
```

### 장점
- ✅ 로컬 환경에서 실시간 테스트 가능
- ✅ ngrok 웹 대시보드에서 요청/응답 확인
- ✅ HTTPS 자동 제공

### 단점
- ⚠️ 무료 플랜은 URL이 재시작 시 변경됨
- ⚠️ 동시 연결 제한
</details>

---

## 디버깅

### webhook.site 활용
실제 웹훅 데이터 구조를 확인하고 싶다면:

1. https://webhook.site 접속
2. 고유 URL 복사
3. NICEPAY 웹훅 URL로 등록
4. 웹 UI에서 실시간 요청 확인

**용도**:
- 웹훅 데이터 구조 확인
- Signature 값 확인
- 헤더 정보 확인

---

## 완료 체크리스트

### 필수 테스트
- [ ] 카드 결제 → 웹훅 수신 확인
- [ ] Signature 검증 구현
- [ ] 가상계좌 2단계 웹훅 확인 (발급 + 입금)
- [ ] 취소 웹훅 수신 확인

### 검증 사항
- [ ] `HTTP 200` + `text/html` + `"OK"` 응답
- [ ] 중복 처리 방지 로직 구현
- [ ] 금액 일치 확인
- [ ] 주문 상태 정상 업데이트

---

## 다음 단계

- [1 Transaction 웹훅 & 승인금액검증](webhook-1transaction.md) - 1 Transaction 방식 특화 가이드
- [웹훅 거래통보 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/hook.md)
- [웹훅 플로우 다이어그램](diagrams/flow-webhook.md)
