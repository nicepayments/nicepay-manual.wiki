# 정기결제 연동

## 정기결제 서비스 연동

### 빌키 발급

- [빌키 발급 API 요청 명세](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EC%9A%94%EC%B2%AD-%EB%AA%85%EC%84%B8-body)

가맹점은 정기결제 서비스를 고객에게 제공하기 위해 빌키 발급 API를 사용하여야 합니다.

빌키 발급 API를 사용하기 위해서는 사전에 고객의 결제정보를 받아 encData 값을 만들어 보내야 합니다.

개인정보보호법에 따라 고객의 개인정보 및 결제 정보가 저장되고 재사용됨을 고객에게 명확히 알려야 합니다.

- [약관 조회](https://github.com/nicepayments/nicepay-manual/blob/main/api/status-terms.md)

```bash
curl -X POST 'https://api.nicepay.co.kr/v1/subscribe/regist'         # (1) 빌키발급을 위한 endpoint
-H 'Content-Type: application/json' 
-H 'Authorization: Basic ZWVjOGQzNTA4Y2IwNDI1ZGI5NTViMzBiZjM5...' 
-D '{
	"encData":"{암호화된 결제정보 데이터}"                           # (2) 결제정보 암호화 AES128 or AES256
	, "orderId":"{상점 거래 고유번호}"                               # (3) 결제 요청이 중복으로 발생하지 않도록 가맹점에서 생성하는 유니크한 ID
	, "encMode":"{null or A2}" # null: AES128, A2: AES256            # (4) 암호화 모드 (null: AES128, A2: AES256)
}'
```

- (1): `curl -X POST 'https://api.nicepay.co.kr/v1/subscribe/regist'`
    - 빌키 발급을 위한 endpoint

- (2): `"encData":"{암호화된 결제정보 데이터}"`
    - 고객의 결제정보를 AES128, AES256 알고리즘 방식으로 암호화한 데이터
    - encMode 값이 null로 빈 값을 보내는 경우 AES128로 암호화 해야하고, encMode의 값을 A2로 설정했다면 encData는 AES256 알고리즘으로 암호화
    - [encData 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#encdata-%ED%95%84%EB%93%9C-%EC%83%81%EC%84%B8)

- (3): `orderId":"{상점 거래 고유번호}"`
    - 가맹점의 요청이 중복처리 되지 않도록, 가맹점은 unique한 ID 값을 설정
    - 나이스페이먼츠는 가맹점의 API 요청시 orderId의 중복을 검증하여 동일한 요청정보가 여러 차례 발생하지 않도록 함

- (4): `"encMode":"{null or A2}"`
  - 암호화 알고리즘을 사용하여 만든 encData로 빌키 발급을 요청하려고 할 때, 나이스페이먼츠에 encData를 어떤 방식으로 만들었는지를 전달하는 필드 값
  - encMode 필드의 값을 설정하지 않는 경우, 나이스페이먼츠는 AES128 알고리즘 방식이라 판단하고 검증하고, A2로 설정하는 경우 AES256 알고리즘 방식이라 판단하고 검증

#### encData 구현 방식 (AES128, AES256)

- [encData 명세서](https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#encdata-%ED%95%84%EB%93%9C-%EC%83%81%EC%84%B8)

**encData**의 구성요소는 **카드번호**, **유효기간**(YY, MM), **생년월일 / 사업자번호**, **카드 비밀번호**로 구성되어 있습니다.

기본 값으로 모든 필드를 사용해야하며 일부 계약조건에 따라 달라질 수 있습니다.

- **encData 필드 암호화 예시 (AES-128)**
    - secretKey를 암호키로 사용

```bash
- 평문  : cardNo=1234567890123456&expYear=25&expMonth=12&idNo=800101&cardPw=12
- 암호키 : 2dcc2a0d63bf4694 (SecretKey 앞16자리)
- 암호화결과 : `2127975b6d82c36136ba8197a997a994f6c086ff75a6d35e514c54a1e686545e60b76f11bec706de1082e43dd74ae5c5f0709dc1eca6c3cd20e1c0e9e9b7a85c6505461c91c865d82072e41ba5284bd7`
```

- **encData 필드 암호화 예시 (AES-256)**
    - secretKey를 암호키로 사용
    - secretKey의 앞 16자리를 IV 값으로 사용

```bash
- 평문 : cardNo=1234567890123456&expYear=25&expMonth=12&idNo=800101&cardPw=12
- 암호키 : 2dcc2a0d63bf469490bb19a201be3735
- IV  : 2dcc2a0d63bf4694 (SecretKey 앞16자리)
- 암호화결과 : `6ecfe97e521bc67c3053d74a9dbdba53033d343fc9e8e38e730964b22ef2e4a59607171b00a9da977141b3f79fffa1e80a16c08bc58666b479f554a966a363414347e62f2621f8df220c7a4a545592d0`
```

#### 빌링키의 특징

1개의 결제수단으로 N개의 빌링키가 생성될 수 있으며, 만료처리가 되지 않은 빌키는 모두 사용가능합니다.

#### 빌키 발급 코드

- [빌키 발급 테스트 코드 (with SpringBoot)](https://github.com/nicepayments/nicepay-springboot/blob/01f5440b70bc2608680c8bcde2e26fa25d974e41/untact-test-sample/src/test/java/kr/co/nicepay/untact/subscribe/SubscribeCommandClientTest.java#L48)

빌키 발급을 위한 요청 명세를 `SubscribePaymentsReq`라 정의하고, `orderId(주문ID)`, `creditCard(신용카드)`를 포함하여

`Pair<Integer, SubscribeCreatePgRes> issueResponse = subscribeCommandClient.issue(subscribeCreatePgReq);`를 통해 발급요청 후 반환
타입으로 HttpStatus code, `SubscribeCreatePgRes`라는 빌키 발급 응답 명세를 받도록 하였습니다.

```java

@DisplayName("정기결제 시나리오 테스트")
@TestInstance(PER_CLASS)
@TestMethodOrder(value = MethodOrderer.OrderAnnotation.class)
class SubscribeCommandClientTest extends CardInfTest {

    @Order(1)
    @DisplayName("정기결제 빌키발급 테스트")
    @Test
    void issueBillingTest() {
        // given
        // ...

        SubscribeCreatePgReq subscribeCreatePgReq =
                new SubscribeCreatePgReq.Builder(
                        orderId                                         /* 주문정보 ID */
                        , creditCard()                                  /* 테스트용 카드정보 */)
                        .returnCharSet(StandardCharsets.UTF_8.name())   /* 캐릭터셋(charset) */
                        .build();

        // when
        Pair<Integer, SubscribeCreatePgRes> issueResponse = subscribeCommandClient.issue(subscribeCreatePgReq); /* 빌키 발급 요청 */

        // then
        // ...
    }
}
```

### 빌키 승인

