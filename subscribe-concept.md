# 정기결제 서비스

- [빌링 서비스](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌링)

정기결제 서비스는 특정 주기에 따라 자동으로 결제를 진행하는 서비스를 이야기 합니다.

## 정기결제 서비스란?

정기결제 서비스는 사용자의 동의 하에 정해진 금액을 정해진 주기로 자동으로 결제하는 서비스입니다.

---

### 정기결제 서비스의 특징

가맹점에서는 정기결제 서비스를 제공하여 아래와 같은 효과를 얻을 수 있습니다.

1. **예측 가능한 수입 창출**:

정기결제 서비스를 통해 고정된 주기로 수입이 발생하므로, 수익 예측이 용이해지고 재무 관리 및 향후 비즈니스 계획 수립이 용이해집니다.

2. **고객 유지 및 이탈 방지**:

정기결제는 고객에게 자동적인 결제의 편의성을 제공하면서 동시에 해당 서비스나 제품에 대한 꾸준한 이용 습관을 형성시킵니다.
이로 인해 고객의 이탈율이 감소하며, 가맹점과 고객 사이에 장기적인 신뢰 관계를 구축할 수 있습니다.
결과적으로, 정기결제는 가맹점에게 안정적인 수익과 지속 가능한 비즈니스 성장의 기반이 됩니다.

3. **효율적인 운영**:

고객이 매번 결제를 진행하는 것이 아니라 자동으로 결제가 이루어지므로, 매번의 결제 처리와 관련된 작업량이 줄어들어 운영의 효율성이 향상됩니다.

결론적으로, 정기결제 도입은 안정적인 수익 흐름을 확보하고 고객 이탈율을 줄여, 장기적인 고객 관계를 구축하는 데 큰 도움이 됩니다.


---

### 정기결제 서비스의 흐름

정기결제 서비스를 위해 가맹점은 아래와 같은 흐름을 따릅니다.

빌링 결제창 호출 -> 빌키 확정 -> 빌키 승인 -> 빌키 삭제

### 빌링 결제창 호출

- [빌링 결제창 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌링-결제창-호출)
- [빌링 결제창 호출 연동](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌링-결제창-호출)

빌링 결제창 호출은 고객이 정기결제에 쓸 결제수단을 인증하는 단계입니다.
고객의 카드정보는 나이스페이먼츠 빌링 결제창에서만 입력되며, 가맹점은 카드정보를 받거나 저장하지 않습니다.

- **빌링 결제창 호출**: 가맹점은 결제창을 `isBill: "Y"`, `amount: 0`으로 호출합니다.

- **결제수단 인증**: 고객은 빌링 결제창에서 결제수단을 인증합니다.

- **인증 결과 전달**: 나이스페이먼츠는 인증 결과를 가맹점의 `returnUrl`로 전달합니다. 이 단계에서는 BID가 발급되지 않습니다.

### 빌키 확정

- [빌키 확정 API 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키확정)
- [빌키 확정 연동](https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration#빌키-확정)

빌키 확정은 빌링 결제창 인증 결과로 BID를 발급받는 단계입니다.

- **빌키 확정 요청**: 가맹점 서버는 인증 결과를 검증한 뒤, 인증 후 10분 안에 받은 tid로 빌키 확정을 요청합니다.

- **빌키 저장**: 가맹점은 발급된 BID를 저장하고, 이후 빌키 승인에 사용합니다.

<img src="https://raw.githubusercontent.com/nicepayments/nicepay-manual/main/image/payment-subscribe-window.svg" width="800px">

### 빌키 승인 (정기결제 승인 실행)

- [빌키 승인 API 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키승인)

빌링키 승인 과정은 가맹점이 저장한 빌키를 사용하여 나이스페이먼츠에 결제 승인을 요청하는 단계입니다.
이 과정은 기본적으로 다음과 같은 순서로 이루어집니다:

- **승인 요청**: 가맹점은 미리 발급받아 저장해둔 빌링키와 함께 결제 금액, 상품 정보 등 필요한 결제 상세 정보를 포함하여 나이스페이먼츠에 승인 요청을 합니다.

- **빌링키 유효성 검사**: 나이스페이먼츠는 요청받은 빌링키의 유효성을 검사합니다. 이때, 빌링키가 정상적으로 발급된 것인지, 만료되지 않았는지 등의 여부를 확인합니다.

- **실제 결제 처리**: 빌링키의 유효성이 확인되면, 나이스페이먼츠는 빌링키와 연동된 고객의 실제 결제 수단(예: 신용카드)를 통해 제휴사로 결제 요청을 보냅니다.

- **승인 결과 반환**: 결제가 성공적으로 처리되면, 나이스페이먼츠는 가맹점에게 승인 결과를 전달합니다.

- **가맹점 처리**: 가맹점은 나이스페이먼츠로부터 받은 승인 결과를 기반으로 필요한 내부 처리를 진행합니다.

<img src="https://raw.githubusercontent.com/nicepayments/nicepay-manual/main/image/payment-subscribe-billing.svg" width="800px">

가맹점 서버는 결제일마다 아래 순서로 빌키 승인을 처리합니다.

1. 스케줄러가 결제일(매월 1일, 매주 월요일 등)에 결제 대상(BID, 고객정보, 결제금액)을 조회합니다.
2. 고객별로 `POST /v1/subscribe/{bid}/payments`에 `orderId`, `amount`, `goodsName`을 보내 승인을 요청합니다.
3. 승인에 성공하면 TID, 승인번호, 결제일시를 저장하고 고객에게 결제 완료를 알립니다.
4. 승인에 실패하면 실패 내역(`resultCode`, `resultMsg`)을 기록하고 고객에게 결제수단 확인을 요청합니다.

### 빌키 삭제 (구독 해지)

- [빌키 삭제 API 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키삭제)

빌링키 삭제는 고객의 결제 정보를 더 이상 사용하지 않을 경우나 고객의 요청에 따라 해당 빌링키를 폐기하는 과정입니다.<br/>
빌링키 삭제는 주로 다음과 같은 상황에서 이루어집니다.

- **고객의 요청**: 고객이 정기결제 서비스의 해지나 가맹점에서의 서비스 이용 종료를 원할 때 빌링키를 삭제할 필요가 있습니다.

- **가맹점의 정책**: 일정 기간동안 빌링키를 사용하지 않는 고객, 또는 특정 조건에 따라 서비스를 제공하지 않게 된 고객의 빌링키를 정기적으로 삭제할 수 있습니다.

<img src="https://raw.githubusercontent.com/nicepayments/nicepay-manual/main/image/payment-subscribe-expire.svg" width="800px">

가맹점은 빌키 삭제 응답을 받은 뒤, 저장해 둔 BID를 삭제하거나 만료 상태로 바꿉니다.
