# 웹훅 개념 & F&Q

> 웹훅의 개념, 필요성, 발송 시점을 이해하고 자주 묻는 질문을 확인하는 가이드

---

## 웹훅이란?

**웹훅(Webhook)** 은 특정 이벤트가 발생했을 때 미리 지정된 URL로 HTTP 요청을 자동으로 보내는 방식입니다.

이를 통해 서버나 웹 애플리케이션은 실시간으로 데이터를 교환하거나 특정 작업을 수행할 수 있습니다.

### NICEPAY에서 웹훅의 역할
결제 승인, 취소 시 성공 건에 대해서 등록한 URL로 결제 처리 결과를 **실시간 통보**합니다.

---

## 웹훅이 필요한 경우

### 1. 가상계좌 결제 (필수 ⭐)

가상계좌는 **2번의 웹훅**을 받게 됩니다:

1. **발급 통보** (`status: "ready"`)
   - 가상계좌 번호가 생성되었을 때
   - 고객에게 입금 안내 필요

2. **입금 통보** (`status: "paid"`)
   - 실제 입금이 완료되었을 때
   - 주문 처리 진행

발급과 입금 시점이 다르기 때문에 웹훅이 **필수**입니다.

자세한 테스트: [3. 웹훅 테스트 (실제 결제)](webhook-test.md#가상계좌-테스트)

---

### 2. 1 Transaction 방식 (강력 권장 ⭐)

1 Transaction 방식은 NICEPAY가 인증과 승인을 모두 처리하고 `returnUrl`로 결과를 전달합니다.

#### 문제점
```
고객 결제 → NICEPAY 인증+승인 → returnUrl 응답 (타임아웃 발생!)
```

**네트워크 타임아웃 시**:
- ❌ 결제는 성공했지만 가맹점은 결과를 받지 못함
- ❌ 고객은 결제 완료 페이지를 보지 못함
- ❌ 주문 상태가 불확실한 상태로 남음

#### 해결책
```
고객 결제 → NICEPAY 인증+승인 → ┬→ returnUrl (메인)
                                  └→ 웹훅 (백업)
```

**웹훅을 백업 플로우로 사용**:
- ✅ returnUrl 타임아웃 시에도 웹훅으로 결과 수신
- ✅ 결제 누락 방지
- ✅ 안정적인 주문 처리

자세한 구현: [4. 1 Transaction 웹훅 (이중화)](webhook-1transaction.md)

---

### 3. 2 Transaction 방식 (선택)

2 Transaction 방식은 승인 API 호출 후 응답으로 결제 결과를 받습니다.

- 승인 API 응답으로 결제 처리 가능
- 웹훅은 **알림 용도**로 활용
- 필수는 아니지만 권장 (취소 통보, 모니터링 등)

---

## 웹훅 발송 시점

NICEPAY는 다음 이벤트 발생 시 웹훅을 전송합니다:

| 이벤트            | 설명                         | status      |
|----------------|----------------------------|-------------|
| 💳 **결제 승인**   | 모든 지불수단의 결제가 완료되었을 때       | `paid`      |
| 🏦 **가상계좌 발급** | 가상계좌 번호가 채번되었을 때           | `ready`     |
| 💰 **가상계좌 입금** | 가상계좌에 입금이 완료되었을 때          | `paid`      |
| ↩️ **결제 취소**   | API 또는 가맹점관리자에서 취소 처리되었을 때 | `cancelled` |

---

<details open>
<summary><h2 style="display:inline">필수 응답 형식</h2></summary>

웹훅 엔드포인트는 다음 형식으로 **반드시** 응답해야 합니다:

```
HTTP/1.1 200 OK
Content-Type: text/html

OK
```

### ⚠️ 주의사항
- HTTP Status: **반드시 200**
- Content-Type: **반드시 text/html** (application/json 불가!)
- Response Body: **반드시 "OK" 문자열**

잘못된 응답 시:
- 웹훅 등록/수정 실패
- 웹훅 재전송 발생 (최대 5회)

</details>

---

## F&Q

<details>
<summary>Q1. "HTTP response body에 'OK' 문자열을 응답해주세요" 메시지가 나옵니다</summary>

**원인**:
- Content-Type이 `application/json`
- Response Body가 "OK"가 아님
- HTTP Status가 200이 아님

**해결**:
웹훅 엔드포인트가 다음 형식으로 응답하는지 확인하세요:

```
HTTP/1.1 200 OK
Content-Type: text/html

OK
```

**잘못된 예시**:
```javascript
// ❌ JSON 응답
res.json({ success: true });

// ❌ 다른 문자열
res.send('SUCCESS');

// ❌ 잘못된 Content-Type
res.status(200).json('OK');
```

**올바른 예시**:
```javascript
// ✅ 올바른 응답
res.status(200).type('text/html').send('OK');
```

자세한 해결: [2. 웹훅 URL 등록 및 관리](webhook-management.md#문제-해결)
</details>

<details>
<summary>Q2. 웹훅이 계속 재전송됩니다</summary>

**원인**:
1. 웹훅 엔드포인트에서 `HTTP 200` + `"OK"`를 제대로 응답하지 않음
2. 처리 시간이 너무 오래 걸려 타임아웃 발생 (30초 초과)

**해결 방법 1**: 올바른 응답 형식 확인
```javascript
app.post('/webhook', (req, res) => {
  res.status(200).type('text/html').send('OK');
});
```

**해결 방법 2**: 즉시 응답 후 백그라운드 처리
```javascript
app.post('/webhook', (req, res) => {
  // 즉시 OK 응답 (필수)
  res.status(200).type('text/html').send('OK');

  // 백그라운드 처리
  setImmediate(async () => {
    await processWebhook(req.body);
  });
});
```

**재시도 정책**:
- 1차 재시도: 30초 후
- 2차 재시도: 1분 후
- 3차 재시도: 5분 후
- 4차 재시도: 30분 후
- 5차 재시도: 1시간 후
- 최대 5회 재시도 후 실패 처리
</details>

<details>
<summary>Q3. 가상계좌는 웹훅을 몇 번 받나요?</summary>

**답변**: 가상계좌는 **2번**의 웹훅을 받습니다.

### 1차 웹훅: 발급 통보
```json
{
  "status": "ready",
  "vbank": {
    "vbankNumber": "12345678901234",
    "vbankExpDate": "2024-01-20T23:59:59+09:00"
  }
}
```
**처리 내용**:
- 가상계좌 정보 저장
- 고객에게 입금 안내 (이메일/SMS)

### 2차 웹훅: 입금 통보
```json
{
  "status": "paid",
  "paidAt": "2024-01-16T10:30:00+09:00"
}
```
**처리 내용**:
- 주문 상태 업데이트
- 상품 배송 준비
- 입금 완료 알림

**주의**: `status` 필드로 구분하여 각각 다르게 처리해야 합니다.

자세한 테스트: [3. 웹훅 테스트 (실제 결제)](webhook-test.md#가상계좌-테스트)
</details>

<details>
<summary>Q4. 웹훅과 returnUrl 중 어느 것이 먼저 오나요?</summary>

**답변**: **동시에** 전송됩니다 (1 Transaction 방식).

```
결제 완료
    ├─→ returnUrl (메인 플로우)
    └─→ 웹훅 (백업 플로우)

거의 동시 전송 (차이: 수 ms ~ 수백 ms)
```

### 중복 처리 방지 필수!
두 요청 모두 주문을 처리하려고 시도하므로, 중복 방지 로직이 **필수**입니다.

**중복 처리 방지 예제**:
```javascript
async function isProcessed(orderId) {
  // Redis 또는 DB에서 확인
  const exists = await redis.exists(`order:${orderId}`);

  if (!exists) {
    // 처음 처리하는 경우
    await redis.setex(`order:${orderId}`, 3600, '1');
    return false; // 처리 진행
  }

  return true; // 이미 처리됨
}

// returnUrl 핸들러
app.get('/return', async (req, res) => {
  if (await isProcessed(req.query.orderId)) {
    return res.send('이미 처리됨');
  }
  await processOrder(req.query.orderId);
});

// 웹훅 핸들러
app.post('/webhook', async (req, res) => {
  res.status(200).type('text/html').send('OK');

  setImmediate(async () => {
    if (await isProcessed(req.body.orderId)) {
      return; // 이미 처리됨
    }
    await processOrder(req.body.orderId);
  });
});
```

자세한 구현: [4. 1 Transaction 웹훅 (이중화)](webhook-1transaction.md#중복-처리-방지)
</details>

<details>
<summary>Q5. 웹훅을 받지 못합니다</summary>

**원인 체크리스트**:

### 1. 웹훅 URL이 등록되어 있는지 확인
```bash
curl -X GET 'https://api.nicepay.co.kr/v1/webhook' \
-H 'Content-type: application/json' \
-H 'Authorization: Basic {base64(clientId:secretKey)}'
```

**확인 사항**:
- [ ] `urls` 배열에 URL이 존재하는지
- [ ] `method` (card, vbank 등)가 올바른지

### 2. 서버가 실행 중인지 확인
```bash
# 서버 상태 확인
curl https://your-domain.com/webhook/nicepay
```

### 3. HTTPS 인증서가 유효한지 확인
```bash
openssl s_client -connect your-domain.com:443
```

**확인 사항**:
- [ ] 인증서 만료일
- [ ] 인증서 체인 유효성

### 4. 방화벽 설정 확인
- [ ] 인바운드 규칙에서 NICEPAY IP 허용
- [ ] 포트 443 (HTTPS) 오픈

### 5. 로드밸런서/프록시 설정 확인
- [ ] nginx/apache에서 `/webhook` 경로 라우팅 설정
- [ ] 프록시 타임아웃 설정 (최소 30초 이상)

등록 방법: [2. 웹훅 URL 등록 및 관리](webhook-management.md)
</details>

---

## 다음 단계

웹훅 개념을 이해했다면 다음 단계로 진행하세요:

### 4단계 학습 흐름

```
1. ✅ 웹훅 개념 & F&Q (현재 페이지)
   ├─ 웹훅이 무엇인지 이해
   ├─ 필요성 파악 (가상계좌, 1 Transaction)
   └─ 발송 시점 및 응답 형식 확인

2. 웹훅 URL 등록 및 관리
   ├─ API로 웹훅 URL 등록
   ├─ 샘플 거래통보 확인
   └─ 조회/수정/삭제

3. 웹훅 테스트 (실제 결제)
   ├─ 카드 결제로 웹훅 수신
   ├─ 가상계좌 2단계 확인
   └─ Signature 검증

4. 1 Transaction 웹훅 (이중화) ⭐ 1 Transaction 사용 시 필수
   ├─ returnUrl + 웹훅 이중화
   ├─ 승인금액검증 API
   └─ 중복 처리 방지
```

### 다음으로 이동

**모든 개발자 (필수)**:
- 👉 [2. 웹훅 URL 등록 및 관리](webhook-management.md)

**1 Transaction 개발자 (강력 권장)**:
- 👉 [4. 1 Transaction 웹훅 (이중화)](webhook-1transaction.md)를 꼭 확인하세요!

---

### 추천 경로

**2 Transaction 개발자**:
```
1 (개념) → 2 (등록) → 3 (테스트) → 완료 ✅
```

**1 Transaction 개발자**:
```
1 (개념) → 2 (등록) → 3 (테스트) → 4 (이중화) → 완료 ✅
```

---

## 관련 문서

### 가이드
- [2. 웹훅 URL 등록 및 관리](webhook-management.md)
- [3. 웹훅 테스트 (실제 결제)](webhook-test.md)
- [4. 1 Transaction 웹훅 (이중화)](webhook-1transaction.md)

### API 명세
- [웹훅 거래통보 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/hook.md)
- [웹훅 URL 등록 API](https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-create.md)

### 다이어그램
- [웹훅 플로우 다이어그램](diagrams/flow-webhook.md)
