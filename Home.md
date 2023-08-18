# 비대면 플랫폼 가이드

## 공통

- [인증 & 승인 개념 이해하기](https://github.com/nicepayments/nicepay-manual/wiki/concept_auth_and_approve)

## 샌드박스 서비스

- 이용가능한 샌드박스 서비스
    - [샌드박스 결제창](https://github.com/nicepayments/nicepay-manual/wiki/%EC%83%8C%EB%93%9C%EB%B0%95%EC%8A%A4-%EA%B2%B0%EC%A0%9C%EC%B0%BD)
    - [샌드박스 API](https://github.com/nicepayments/nicepay-manual/wiki/%EC%83%8C%EB%93%9C%EB%B0%95%EC%8A%A4-API)
- 인증 & 승인 서비스 연동하기
    - [2transaction 연동 (basic 인증)](https://github.com/nicepayments/nicepay-manual/wiki/sandbox-2transaction)
    - [1transaction 연동]()

## 운영 서비스

- 이용가능한 서비스
    - [결제창](https://github.com/nicepayments/nicepay-manual/wiki/%EC%9A%B4%EC%98%81-%EA%B2%B0%EC%A0%9C%EC%B0%BD)
    - [API](https://github.com/nicepayments/nicepay-manual/wiki/%EC%9A%B4%EC%98%81-API)
- 인증 & 승인 서비스 연동하기
    - [2transaction 연동 (basic 인증)]()
    - [1transaction 연동]()
- 정기결제 연동하기
    - [정기결제 시나리오]()
- 웹훅 연동하기
    - [결제수단 웹훅 URL 등록하기]()
    - [웹훅 테스트]()
    - [웹훅 시나리오]()

## 웹뷰 연동하기

- 웹뷰(WebView) 연동
    - [웹뷰 연동하기](https://github.com/nicepayments/nicepay-manual/wiki/app-webview)
    - [3rd Party appScheme 리스트](https://github.com/nicepayments/nicepay-manual/wiki/app-3rd-party-app-scheme)

## API 명세서

| 설명                                                                                                                                                                                  | method | endPoint                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|----------------------------------------------|
| [결제창(1transaction)](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-client.md#%EA%B2%B0%EC%A0%9C%EC%B0%BD-client-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8) |        |                                              |
| [결제창(2transaction)](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EA%B2%B0%EC%A0%9C%EC%B0%BD-server-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8) |        |                                              |
| [accessToken 발급](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-access-token.md)                                                                              | POST   | /v1/access-token                             |
| [승인](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EC%8A%B9%EC%9D%B8)                                                                      | POST   | /v1/payments/{tid}                           |
| [취소](https://github.com/nicepayments/nicepay-manual/blob/main/api/cancel.md#%EC%B7%A8%EC%86%8C%ED%99%98%EB%B6%88)                                                                   | POST   | /v1/payments/{tid}/cancel                    |
| [망상취소](https://github.com/nicepayments/nicepay-manual/blob/main/api/cancel.md#%EB%A7%9D%EC%B7%A8%EC%86%8C)                                                                          | POST   | /v1/payments/netcancel                       |
| [거래조회 - tid](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-transaction.md#%EA%B1%B0%EB%9E%98%EC%A1%B0%ED%9A%8Ctid-%ED%99%9C%EC%9A%A9)                         | GET    | /v1/payments/{tid}                           |
| [거래조회 - orderId](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-transaction.md#%EA%B1%B0%EB%9E%98%EC%A1%B0%ED%9A%8Corderid-%ED%99%9C%EC%9A%A9)                 | GET    | /v1/payments/find/{orderId}                  |
| [빌키발급](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%ED%82%A4%EB%B0%9C%EA%B8%89)                                                      | POST   | /v1/subscribe/regist                         |
| [빌키승인](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%ED%82%A4%EC%8A%B9%EC%9D%B8)                                                      | POST   | /v1/subscribe/{bid}/payments                 |
| [빌키삭제](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%ED%82%A4%EC%82%AD%EC%A0%9C)                                                      | POST   | /v1/subscribe/{bid}/expire                   |
| [현금영수증 발급](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-receipt.md#%ED%98%84%EA%B8%88%EC%98%81%EC%88%98%EC%A6%9D-%EB%B0%9C%EA%B8%89)                        | POST   | /v1/receipt                                  |
| [현금영수증 취소 - tid](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-receipt.md#%ED%98%84%EA%B8%88%EC%98%81%EC%88%98%EC%A6%9D-%EC%B7%A8%EC%86%8C)                  | POST   | /v1/receipt/{tid}/cancel                     |
| [현금영수증 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-receipt.md#%ED%98%84%EA%B8%88%EC%98%81%EC%88%98%EC%A6%9D-%EC%A1%B0%ED%9A%8C)                        | GET    | /v1/receipt/{tid}                            |
| [카드 이벤트 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-event.md)                                                                                           | GET    | /v1/card/event                               |
| [카드 무이자 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-interest.md)                                                                                        | GET    | /v1/card/interest-free                       |
| [약관조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-terms.md)                                                                                                | GET    | /v1/terms                                    |
| [승인금액검증](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-client.md#%EC%8A%B9%EC%9D%B8-%EA%B8%88%EC%95%A1-%EA%B2%80%EC%A6%9D)                            | POST   | /v1/check-amount/{tid}                       |
| [체크아웃 발급](https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-create.md)                                                                                 | POST   | /v1/checkout                                 |
| [체크아웃 승인](https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-pay-and-approve.md)                                                                        | POST   | /v1/checkout/pay/{merchantToken}/{sessionId} |
| [체크아웃 만료](https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-expire.md)                                                                                 | POST   | /v1/checkout/{sessionId}/expire              |
| [체크아웃 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-status-retrieve.md)                                                                        | GET    | /v1/checkout/{sessionId}                     |
| [체크아웃 거래 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-transaction-retrieve.md)                                                                | GET    | /v1/payments/checkout/{sessionId}            |
| [체크아웃 거래 취소](https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-transaction-cancel.md)                                                                  | POST   | /v1/payments/checkout/{sessionId}/cancel     |
| [웹훅 등록](https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-create.md)                                                                                     | POST   | /v1/webhook                                  |
| [웹훅 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-retrieve.md)                                                                                   | GET    | /v1/webhook                                  |
| [웹훅 수정](https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-update.md)                                                                                     | POST   | /v1/webhook/{method}/update                  |
| [웹훅 삭제](https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-delete.md)                                                                                     | POST   | /v1/webhook/{method}/delete                  |
| [거래통보](https://github.com/nicepayments/nicepay-manual/blob/main/api/hook.md)                                                                                                        |        |                                              |