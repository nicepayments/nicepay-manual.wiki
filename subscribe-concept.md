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

빌링키 발급 -> 빌링키 승인 -> 빌링키 삭제

### 빌키 발급 프로세스

- [빌키 발급 API 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#요청-명세-body)

빌키 발급은 정기결제를 위한 핵심 과정으로, 고객의 결제 정보를 안전하게 보호하면서도, 가맹점이 이후 정기결제를 수행할 수 있게 하는 메커니즘이 있습니다.

- **고객 결제정보 수집**: 가맹점은 고객으로부터 필요한 결제정보(신용카드 번호, 유효일, 주민번호 및 사업자번호, 카드 비밀번호 등, 카유주비)를 수집합니다.

- **암호화**: 수집된 결제정보는 보안을 위해 가맹점에서 암호화 처리를 진행합니다.

- **나이스페이먼츠 전송**: 암호화된 결제정보를 가맹점이 나이스페이먼츠에 전송합니다.

- **결제정보 유효성 검증**: 나이스페이먼츠는 전달받은 결제정보의 유효성을 검증합니다. 이 과정에서 실제로 유효한 카드 정보인지, 만료되지 않았는지 등을 확인합니다.

- **빌키 생성 및 발급**: 유효성 검증이 통과된 결제정보에 대하여 나이스페이먼츠는 빌링키(빌키)를 생성합니다. 이 빌키는 특정 고객의 결제 수단에 접근할 수 있는 고유한 키 값으로, 실제 결제정보 대신 사용됩니다.

- **가맹점에 빌키 전송**: 생성된 빌키를 나이스페이먼츠가 가맹점에게 전송합니다.

- **빌키 저장 및 활용**: 가맹점은 전달받은 빌키를 안전하게 저장하고, 정기결제가 필요할 때마다 해당 빌키를 활용하여 승인 요청을 나이스페이먼츠에 전송합니다.

```mermaid
sequenceDiagram
    actor Customer as 고객
    participant Merchant as 가맹점 서버
    participant NICEPAY as NICEPAY 서버
    participant CardCo as 카드사

    Customer->>Merchant: 1. 정기결제 서비스 신청
    Merchant->>Customer: 2. 약관 동의 요청<br/>(개인정보 수집/이용)
    Customer->>Merchant: 3. 약관 동의 + 결제정보 입력<br/>(카드번호, 유효기간, 생년월일, 카드PW)

    rect rgb(255, 240, 245)
        Note over Merchant: 🔐 결제정보 암호화
        Merchant->>Merchant: 4. encData 생성<br/>AES128(secretKey 앞16자리) or<br/>AES256(secretKey 32자, IV 16자)
    end

    Merchant->>NICEPAY: 5. 빌키 발급 요청<br/>POST /v1/subscribe/regist<br/>{encData, orderId, encMode}

    NICEPAY->>NICEPAY: 6. encData 복호화
    NICEPAY->>CardCo: 7. 카드 유효성 확인
    CardCo-->>NICEPAY: 8. 유효성 확인 결과

    alt 유효한 카드
        NICEPAY->>NICEPAY: 9. BID 생성<br/>BIKY + 30자 고유 ID
        NICEPAY-->>Merchant: 10. 빌키 발급 성공<br/>{bid, tid, cardCode, cardName}
        Merchant->>Merchant: 11. BID 저장 (DB)<br/>고객ID와 매핑
        Merchant->>Customer: 12. 구독 등록 완료 안내
    else 유효하지 않은 카드
        NICEPAY-->>Merchant: 10. 빌키 발급 실패
        Merchant->>Customer: 12. 등록 실패 안내
    end
```

### 빌키 승인 (정기결제 승인 실행)

- [빌키 승인 API 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키승인)

빌링키 승인 과정은 가맹점이 저장한 빌키를 사용하여 나이스페이먼츠에 결제 승인을 요청하는 단계입니다.
이 과정은 기본적으로 다음과 같은 순서로 이루어집니다:

- **승인 요청**: 가맹점은 미리 발급받아 저장해둔 빌링키와 함께 결제 금액, 상품 정보 등 필요한 결제 상세 정보를 포함하여 나이스페이먼츠에 승인 요청을 합니다.

- **빌링키 유효성 검사**: 나이스페이먼츠는 요청받은 빌링키의 유효성을 검사합니다. 이때, 빌링키가 정상적으로 발급된 것인지, 만료되지 않았는지 등의 여부를 확인합니다.

- **실제 결제 처리**: 빌링키의 유효성이 확인되면, 나이스페이먼츠는 빌링키와 연동된 고객의 실제 결제 수단(예: 신용카드)를 통해 제휴사로 결제 요청을 보냅니다.

- **승인 결과 반환**: 결제가 성공적으로 처리되면, 나이스페이먼츠는 가맹점에게 승인 결과를 전달합니다.

- **가맹점 처리**: 가맹점은 나이스페이먼츠로부터 받은 승인 결과를 기반으로 필요한 내부 처리를 진행합니다.

```mermaid
sequenceDiagram
	actor Customer as 고객
	participant Scheduler as 스케줄러
	participant Merchant as 가맹점 서버
	participant DB as 가맹점 DB
	participant NICEPAY as NICEPAY 서버
	participant CardCo as 카드사

    Scheduler->>Merchant: 1. 결제일 도래 트리거<br/>(매월 1일, 매주 월요일 등)
    Merchant->>DB: 2. 결제 대상 조회<br/>(BID, 고객정보, 결제금액)
    DB-->>Merchant: 3. 결제 대상 목록

    loop 각 고객별
        Merchant->>NICEPAY: 4. 빌키 승인 요청<br/>POST /v1/subscribe/{bid}/payments<br/>{orderId, amount, goodsName}

        NICEPAY->>CardCo: 5. 결제 승인 요청
        CardCo-->>NICEPAY: 6. 승인 결과

        alt 승인 성공
            NICEPAY-->>Merchant: 7. 승인 성공<br/>{tid, status:paid, approveNo}
            Merchant->>DB: 8. 결제 내역 저장<br/>(TID, 승인번호, 결제일시)
            Merchant->>Customer: 9. 결제 완료 알림<br/>(이메일/SMS)
        else 승인 실패
            NICEPAY-->>Merchant: 7. 승인 실패<br/>{resultCode, resultMsg}
            Merchant->>DB: 8. 실패 내역 기록
            Merchant->>Customer: 9. 결제 실패 안내<br/>결제수단 확인 요청
        end
    end
```

### 빌키 삭제 (구독 해지)

- [빌키 삭제 API 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#빌키삭제)

빌링키 삭제는 고객의 결제 정보를 더 이상 사용하지 않을 경우나 고객의 요청에 따라 해당 빌링키를 폐기하는 과정입니다.<br/>
빌링키 삭제는 주로 다음과 같은 상황에서 이루어집니다.

- **고객의 요청**: 고객이 정기결제 서비스의 해지나 가맹점에서의 서비스 이용 종료를 원할 때 빌링키를 삭제할 필요가 있습니다.

- **가맹점의 정책**: 일정 기간동안 빌링키를 사용하지 않는 고객, 또는 특정 조건에 따라 서비스를 제공하지 않게 된 고객의 빌링키를 정기적으로 삭제할 수 있습니다.

```mermaid
sequenceDiagram
    actor Customer as 고객
    participant Merchant as 가맹점 서버
    participant DB as 가맹점 DB
    participant NICEPAY as NICEPAY 서버

    Customer->>Merchant: 1. 구독 해지 요청
    Merchant->>DB: 2. 고객의 BID 조회
    DB-->>Merchant: 3. BID 정보

    Merchant->>NICEPAY: 4. 빌키 삭제 요청<br/>POST /v1/subscribe/{bid}/expire<br/>{orderId}

    NICEPAY->>NICEPAY: 5. BID 만료 처리
    NICEPAY-->>Merchant: 6. 삭제 완료<br/>{resultCode:0000, bid}

    Merchant->>DB: 7. BID 삭제/만료 상태 업데이트
    Merchant->>Customer: 8. 구독 해지 완료 안내

    Note over NICEPAY: ⚠️ 삭제된 BID로는<br/>더 이상 승인 불가
```
