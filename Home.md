# 비대면 플랫폼 가이드

## 공통

모든 결제 흐름에서 반드시 알아야 할 기본 개념과 용어를 정리했습니다.

- [인증 & 승인 개념 이해하기](https://github.com/nicepayments/nicepay-manual/wiki/concept_auth_and_approve)
- [코드집](https://github.com/nicepayments/nicepay-manual/wiki/code) — HTTP 상태코드, 카드코드, 은행코드, API 응답코드 참조표

## 샌드박스 서비스

실 결제 전에 테스트 계정으로 전체 플로우를 검증할 때 활용하세요.

- 이용가능한 샌드박스 서비스  
  테스트용 결제창과 REST API 도메인을 확인합니다.
    - [샌드박스 결제창](https://github.com/nicepayments/nicepay-manual/wiki/%EC%83%8C%EB%93%9C%EB%B0%95%EC%8A%A4-%EA%B2%B0%EC%A0%9C%EC%B0%BD)
    - [샌드박스 API](https://github.com/nicepayments/nicepay-manual/wiki/%EC%83%8C%EB%93%9C%EB%B0%95%EC%8A%A4-API)
- 인증 & 승인 서비스 연동하기  
  1/2 Transaction 별 호출 단계와 샘플 응답을 확인합니다.
    - [2transaction 연동 (basic 인증)](https://github.com/nicepayments/nicepay-manual/wiki/sandbox-2transaction)
    - [1transaction 연동](https://github.com/nicepayments/nicepay-manual/wiki/sandbox-1transaction)

## 운영 서비스

실제 고객 결제에 적용할 설정과 운영 점검 항목을 제공합니다.

- 이용가능한 서비스  
  운영 도메인, 필수 보안 조건, 결제창 구성 정보를 확인하세요.
    - [결제창](https://github.com/nicepayments/nicepay-manual/wiki/%EC%9A%B4%EC%98%81-%EA%B2%B0%EC%A0%9C%EC%B0%BD)
    - [API](https://github.com/nicepayments/nicepay-manual/wiki/%EC%9A%B4%EC%98%81-API)
- 인증 & 승인 서비스 연동하기  
  운영용 clientId/secretKey로 호출하는 절차와 실패 대응을 확인합니다.
    - [2transaction 연동 (basic 인증)](https://github.com/nicepayments/nicepay-manual/wiki/real-2transaction)
    - [1transaction 연동](https://github.com/nicepayments/nicepay-manual/wiki/real-1transaction)
- 정기결제 연동하기  
  빌키 발급부터 승인/해지까지 고객 동의 절차를 포함합니다.
    - [정기결제 시나리오](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-concept)
    - [정기결제 연동](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration)
- 웹훅 연동하기  
  returnUrl 타임아웃 대비, 재시도 정책, 모니터링 팁을 단계별로 제공합니다.
    - [1. 웹훅 개념 & F&Q](https://github.com/nicepayments/nicepay-manual/wiki/webhook-concept)
    - [2. 웹훅 URL 등록 및 관리](https://github.com/nicepayments/nicepay-manual/wiki/webhook-management)
    - [3. 웹훅 테스트 (실제 결제)](https://github.com/nicepayments/nicepay-manual/wiki/webhook-test)
    - [4. 1 Transaction 웹훅 (이중화)](https://github.com/nicepayments/nicepay-manual/wiki/webhook-1transaction)

## 웹뷰 연동하기

모바일 앱(WebView)에서 결제창을 안정적으로 구동하기 위한 설정과 앱스킴 목록입니다.

- 웹뷰(WebView) 연동  
  플랫폼별 최소 설정과 예외 케이스를 확인하세요.
    - [웹뷰 연동하기](https://github.com/nicepayments/nicepay-manual/wiki/app-webview) — Android/iOS WebView 필수 옵션
    - [3rd Party appScheme 리스트](https://github.com/nicepayments/nicepay-manual/wiki/app-3rd-party-app-scheme) — 외부 앱 호출을 위한 스킴 모음

## API 명세서

| 설명                                                                                                                                                                                                               | method | endPoint                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|-------------------------------|
| [결제창(1transaction)](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-client.md#%EA%B2%B0%EC%A0%9C%EC%B0%BD-client-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8) — 고객이 결제창에서 인증과 승인까지 완료하는 흐름 | Guide  | 결제창 Client 모델 개요              |
| [결제창(2transaction)](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EA%B2%B0%EC%A0%9C%EC%B0%BD-server-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8) — 인증 후 서버에서 승인 API를 호출하는 흐름  | Guide  | 결제창 Server 모델 개요              |
| [accessToken 발급](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-access-token.md)                                                                                                           | POST   | /v1/access-token              |
| [승인](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EC%8A%B9%EC%9D%B8)                                                                                                   | POST   | /v1/payments/{tid}            |
| [취소](https://github.com/nicepayments/nicepay-manual/wiki/api-cancel)                                                                                                                                              | POST   | /v1/payments/{tid}/cancel     |
| [망취소](https://github.com/nicepayments/nicepay-manual/wiki/api-net-cancel)                                                                                                                                         | POST   | /v1/payments/netcancel        |
| [거래조회 - tid](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-transaction.md#%EA%B1%B0%EB%9E%98%EC%A1%B0%ED%9A%8Ctid-%ED%99%9C%EC%9A%A9)                                                      | GET    | /v1/payments/{tid}            |
| [거래조회 - orderId](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-transaction.md#%EA%B1%B0%EB%9E%98%EC%A1%B0%ED%9A%8Corderid-%ED%99%9C%EC%9A%A9)                                              | GET    | /v1/payments/find/{orderId}   |
| [빌키확정](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%ED%82%A4%ED%99%95%EC%A0%95)                                                                                          | POST   | /v1/subscribe/{tid}/issue     |
| [빌키승인](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%ED%82%A4%EC%8A%B9%EC%9D%B8)                                                                                   | POST   | /v1/subscribe/{bid}/payments  |
| [빌키삭제](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%ED%82%A4%EC%82%AD%EC%A0%9C)                                                                                   | POST   | /v1/subscribe/{bid}/expire    |
| [현금영수증 발급](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-receipt.md#%ED%98%84%EA%B8%88%EC%98%81%EC%88%98%EC%A6%9D-%EB%B0%9C%EA%B8%89)                                                     | POST   | /v1/receipt                   |
| [현금영수증 취소 - tid](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-receipt.md#%ED%98%84%EA%B8%88%EC%98%81%EC%88%98%EC%A6%9D-%EC%B7%A8%EC%86%8C)                                               | POST   | /v1/receipt/{tid}/cancel      |
| [현금영수증 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-receipt.md#%ED%98%84%EA%B8%88%EC%98%81%EC%88%98%EC%A6%9D-%EC%A1%B0%ED%9A%8C)                                                     | GET    | /v1/receipt/{tid}             |
| [카드 이벤트 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-event.md)                                                                                                                        | GET    | /v1/card/event                |
| [카드 무이자 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-interest.md)                                                                                                                     | GET    | /v1/card/interest-free        |
| [약관조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-terms.md)                                                                                                                             | GET    | /v1/terms                     |
| [승인금액검증](https://github.com/nicepayments/nicepay-manual/wiki/api-check-amount)                                                                                                                                    | POST   | /v1/check-amount/{tid}        |
| [거래통보](https://github.com/nicepayments/nicepay-manual/blob/main/api/hook.md) — NICEPAY가 가맹점 서버로 전송하는 결제 결과 통보                                                                                                    | POST   | 가맹점 등록 URL(returnUrl/webhook) |

[//]: # (| [웹훅 등록]&#40;https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-create.md&#41;                                                                                                                  | POST   | /v1/webhook                   |)
[//]: # (| [웹훅 조회]&#40;https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-retrieve.md&#41;                                                                                                                | GET    | /v1/webhook                   |)
[//]: # (| [웹훅 수정]&#40;https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-update.md&#41;                                                                                                                  | POST   | /v1/webhook/{method}/update   |)
[//]: # (| [웹훅 삭제]&#40;https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-delete.md&#41;                                                                                                                  | POST   | /v1/webhook/{method}/delete   |)
