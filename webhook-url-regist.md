# 웹훅 URL 등록

## 웹훅 URL 기능이란?

- [웹훅](https://github.com/nicepayments/nicepay-manual/blob/main/api/hook.md#웹훅)

> **웹훅(Webhook) 이란?**

특정 이벤트가 발생했을 때 미리 지정된 URL로 HTTP 요청을 자동으로 보내는 방식을 말합니다.

이를 통해 서버나 웹 애플리케이션은 실시간으로 데이터를 교환하거나 특정 작업을 수행할 수 있습니다.

나이스페이먼츠에서 웹훅 URL 등록은 결제 승인, 취소시 성공 건에 대해서 등록한 URL로 결제처리에 대한 통보를 하는 개념으로 사용됩니다.

> **웹훅 발송(이벤트 발생) 시점**

- 💳 결제(승인) 되었을 때(모든 지불수단)
- 가상계좌가 발급(채번) 되었을 때
- 가상계좌에 결제금액이 입금 되었을 때
- 결제가 취소 처리되었을 때 (API 또는 가맹점관리자 취소)

> **⚠️웹훅 응답 방법 주의 ⚠️**

- 웹훅 응답으로 `HttpStatus: 200`와, `Content-Type: text/html` 타입의 `OK` 문자열 응답 값을 검증합니다.

### 웹훅 URL 등록 방법

- [웹훅 URL등록](https://github.com/nicepayments/nicepay-manual/blob/main/api/hook.md#웹훅)