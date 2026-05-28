# 결제창 Server 승인 모델 명세

[결제창 요청 명세](#결제창-요청-명세) | [인증 응답 명세](#인증-응답-명세) | [승인 요청 명세](#승인-요청-명세) | [승인 응답 명세](#승인-응답-명세)

<br>

## 결제창 요청 명세

`AUTHNICE.requestPay()` 호출 시 전달하는 파라미터 명세입니다.

### 공통

| Parameter    | Type    | 필수 | Byte | 설명 |
|:------------:|:-------:|:----:|:----:|:-----|
| clientId     | String  | O    | 50   | 가맹점 식별코드, NICEPAY가 발급한 가맹점 식별 값 |
| method       | String  | O    | 20   | 결제수단<br>card : 신용카드<br>bank : 계좌이체<br>directCard : 결제창 없이 카드사 바로 노출<br>vbank : 가상계좌<br>cellphone : 휴대폰<br>naverpayCard : 네이버페이-신용카드 전액결제(포인트 이용불가)<br>kakaopay : 카카오페이(카드전액 또는 포인트전액)<br>kakaopayCard : 카카오페이-신용카드 전액결제<br>kakaopayMoney : 카카오페이-머니 전액결제<br>samsungpayCard : 삼성페이 카드전액 결제<br>payco : 페이코<br>ssgpay : SSGPAY<br>cardAndEasyPay : 신용카드와 간편결제 노출<br>*cardAndEasyPay인 경우 cardCode, cardQuota, shopInterest, quotaInterest와 함께 사용불가* |
| orderId      | String  | O    | 64   | 가맹점에서 관리하는 Unique한 주문번호 또는 결제번호<br>결제된 orderId로 재호출 불가 |
| amount       | Integer | O    | 12   | 결제금액 (숫자만) |
| goodsName    | String  | O    | 40   | 상품명<br>doubleQuota(")와 pipLine(&#124;) 2가지 특수문자는 '-'로 대체됨 |
| returnUrl    | String  | O    | 500  | 인증 처리 후 redirect되는 URL |
| mallReserved | String  |      | 500  | 상점 정보 전달용 예비필드<br>returnUrl로 redirect되는 시점에 반환됨<br>JSON string format 권고, 큰따옴표(") 이용불가 |
| mallUserId   | String  |      | 20   | 상점에서 관리하는 사용자 아이디 |
| buyerName    | String  |      | 30   | 구매자 이름 |
| buyerTel     | String  |      | 40   | 구매자 전화번호 (-) 없이 숫자만 입력 |
| buyerEmail   | String  |      | 60   | 구매자 이메일 |
| useEscrow    | Boolean |      | -    | true: 에스크로 거래 / false: 일반거래(default) |
| currency     | String  |      | 3    | KRW:원화, USD:미화달러, CNY:위안화 |
| logoImgUrl   | String  |      | 100  | 로고 이미지의 full URL<br>모바일: width 50 X height 50 / 웹표준: width 94 X height 25 |
| language     | String  |      | 2    | EN:영문 / CN:중문 / KO:국문(Default) |
| returnCharSet| String  |      | 10   | 가맹점 서버의 encoding 방식<br>utf-8(Default) / euc-kr |
| skinType     | String  |      | 10   | 결제창 스킨 설정<br>red / green / purple / gray / dark |

<br>

### 부가세 지정금액

| Parameter  | Type    | 필수 | Byte | 설명 |
|:----------:|:-------:|:----:|:----:|:-----|
| taxFreeAmt | Integer |      | 12   | 전체 거래금액(amount) 중 면세에 해당하는 금액 |

<br>

### 신용카드 & 간편결제

| Parameter    | Type   | 필수 | Byte | 설명 |
|:------------:|:------:|:----:|:----:|:-----|
| cardQuota    | String |      | 100  | 할부개월 설정<br>','를 구분자로 할부개월 나열, 일시불은 반드시 "00"으로 설정<br>ex) cardQuota=03 → 3개월 할부만 가능, 최소금액 50,000원 이상<br>카카오페이·삼성페이·SSGPAY는 cardCode와 함께 설정, 복수설정 불가 |
| cardCode     | String |      | 100  | 특정카드사 선택옵션<br>','를 구분자로 카드코드 나열 ([카드코드 참조](https://github.com/nicepayments/nicepay-manual/wiki/code#카드코드))<br>ex) cardCode=02,04 → 국민, 삼성 카드만 이용 가능 |
| cardShowOpt  | String |      | 50   | 카드사별 인증창 호출방식 옵션<br>1:안심클릭, 2:간편결제, 3:앱카드직접 호출<br>'&#124;'를 구분자로 카드코드 나열<br>ex) CardShowOpt=08:3&#124;02:3<br>이용가능 카드사: 02(국민), 04(삼성), 06(신한), 07(현대), 08(롯데), 12(NH), 15(우리) |

<br>

### 가상계좌

| Parameter       | Type    | 필수 | Byte | 설명 |
|:---------------:|:-------:|:----:|:----:|:-----|
| vbankHolder     | String  | O    | 40   | 가상계좌 (가맹점 상호명, 사용자명) *가상계좌 채번시 필수 |
| vbankValidHours | Integer |      | 4    | 가상계좌 유효시간 (시간 단위)<br>Default: D+7일<br>vbankValidHours와 vbankExpDate가 함께 요청된 경우 vbankValidHours 우선 |
| vbankExpDate    | String  |      |      | 가상계좌 입금 만료일 |

<br>

### 휴대폰

| Parameter | Type    | 필수       | Byte | 설명 |
|:---------:|:-------:|:----------:|:----:|:-----|
| isDigital | Boolean | 휴대폰결제  | -    | true: 컨텐츠, false: 실물 |

<br>

### 다이렉트

| Parameter         | Type   | 필수              | Byte | 설명 |
|:-----------------:|:------:|:-----------------:|:----:|:-----|
| directReceiptType | String |                   | 20   | 현금영수증 발급 유형<br>unPublished: 미발행<br>individual: 개인 소득공제용<br>company: 사업자 지출증빙용 |
| directReceiptNo   | String | 네이버페이-포인트  | 20   | 현금영수증 발행대상 식별정보<br>휴대폰번호(10~11자리) 또는 사업자번호(10자리)<br>'-' 없이 숫자만 입력 |

<br>

### PC 옵션

| Parameter      | Type    | 필수 | Byte | 설명 |
|:--------------:|:-------:|:----:|:----:|:-----|
| disableScroll  | Boolean |      | -    | 결제창 스크롤 생성 여부<br>true: 스크롤 생성 안함(Default)<br>false: 스크롤 생성, 결제창 사이즈 660x825 pixel |
| disableEdgeChk | Boolean |      | -    | Edge브라우저 가이드 Alert 예외 여부<br>true: 가이드문구 노출 안함<br>false: 가이드문구 노출(Default) |
| zIdxHigher     | Boolean |      | -    | NICEPAY Layer z-index 조정 여부<br>true: 최하단 z-index를 11000으로 설정<br>false: default z-index 9999(Default) |

<br>

### Mobile 옵션

| Parameter | Type   | 필수 | Byte | 설명 |
|:---------:|:------:|:----:|:----:|:-----|
| appScheme | String |      | 200  | 모바일 App Scheme 값 (APP 연동인 경우만 사용)<br>Webview 연동 시 카드사 인증 완료 후 가맹점 APP으로 focus가 돌아오기 위한 scheme 값<br>ex) appScheme=nicepaysample:// |

<br>

---

## 인증 응답 명세

```
POST
Accept: application/x-www-form-urlencoded
```

| Parameter      | Type    | 필수   | Byte | 설명 |
|:--------------:|:-------:|:------:|:----:|:-----|
| authResultCode | String  |        | 4    | 인증결과 코드<br>0000: 인증성공 / 그외 인증 실패<br>0000인 경우에만 승인 API 호출 |
| authResultMsg  | String  |        | 500  | 인증결과 메시지 |
| tid            | String  | 성공시 | 30   | 결제 인증 키<br>인증에 성공한 경우(authResultCode=0000)에만 리턴 |
| clientId       | String  |        | 50   | 가맹점 식별코드 |
| orderId        | String  |        | 64   | 상점 거래 고유번호 |
| amount         | Integer |        | 12   | 결제 금액 |
| mallReserved   | String  |        | 500  | 인증 요청시 전달된 mallReserved 값 |
| authToken      | String  |        | 40   | 인증 TOKEN |
| signature      | String  |        | 256  | 위변조 검증 데이터<br>생성규칙: hex(sha256(authToken + clientId + amount + SecretKey))<br>인증에 성공한 경우(authResultCode=0000)에만 리턴 |

> **중요**: `authResultCode`가 `0000`인 경우에만 승인 API를 호출하세요. 인증 응답 시점에서는 결제가 발생하지 않습니다.

<br>

---

## 승인 요청 명세

```
POST /v1/payments/{tid} HTTP/1.1
Host: api.nicepay.co.kr
Authorization: Basic <credentials> or Bearer <token>
Content-type: application/json;charset=utf-8
```

| Parameter     | Type    | 필수 | Byte | 설명 |
|:-------------:|:-------:|:----:|:----:|:-----|
| amount        | Integer | O    | 12   | 결제금액 |
| ediDate       | String  |      | -    | 전문생성일시 (ISO 8601 형식) |
| signData      | String  |      | 256  | 위변조 검증 Data<br>생성규칙: hex(sha256(tid + amount + ediDate + SecretKey)) |
| returnCharSet | String  |      | 10   | 응답파라미터 인코딩 방식<br>utf-8(Default) / euc-kr |

> **중요**: 승인 API 호출 시 read-timeout이 발생하면 망취소를 진행하세요.

<br>

---

## 승인 응답 명세

### 공통

```
Content-type: application/json
```

| Parameter         | Type    | 필수 | Byte | 설명 |
|:-----------------:|:-------:|:----:|:----:|:-----|
| resultCode        | String  | O    | 4    | 결제결과코드<br>0000: 성공 / 그외 실패 |
| resultMsg         | String  | O    | 100  | 결제결과메시지 |
| tid               | String  | O    | 30   | 결제 승인 키 |
| cancelledTid      | String  |      | 30   | 취소 거래 키<br>부분취소시 tid와 다른 값 응답, 취소 요청건에 한하여 응답 |
| orderId           | String  | O    | 64   | 상점 거래 고유번호 |
| ediDate           | String  |      | -    | 응답전문생성일시 ISO 8601 형식 |
| signature         | String  |      | 256  | 위변조 검증 데이터<br>생성규칙: hex(sha256(tid + amount + ediDate + SecretKey)) |
| status            | String  | O    | 20   | 결제 처리상태<br>paid / ready / failed / cancelled / partialCancelled / expired |
| paidAt            | String  | O    | -    | 결제완료시점 ISO 8601 형식, 결제완료가 아닐 경우 0 |
| failedAt          | String  | O    | -    | 결제실패시점 ISO 8601 형식, 결제실패가 아닐 경우 0 |
| cancelledAt       | String  | O    | -    | 결제취소시점 ISO 8601 형식, 취소가 아닐 경우 0 |
| payMethod         | String  | O    | 10   | 결제수단<br>card / vbank / naverpay / kakaopay / payco / ssgpay / samsungpay |
| amount            | Integer | O    | 12   | 결제 금액 |
| balanceAmt        | Integer | O    | 12   | 취소 가능 잔액 |
| goodsName         | String  | O    | 40   | 상품명 |
| mallReserved      | String  |      | 500  | 상점 정보 전달용 예비필드 |
| useEscrow         | Boolean | O    | -    | 에스크로 거래 여부 |
| currency          | String  | O    | 3    | 결제승인화폐단위 (KRW / USD / CNY) |
| channel           | String  |      | 10   | pc / mobile |
| approveNo         | String  |      | 30   | 제휴사 승인 번호 (신용카드, 계좌이체, 휴대폰) |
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
|           | cardName       | String  | O    | 20   | 결제 카드사 이름 (예: 비씨) |
|           | cardNum        | String  |      | 20   | 카드번호 (앞 6자 마지막 4자 제외 마스킹)<br>카카오머니/네이버포인트/페이코포인트 전액결제 거래인 경우 null |
|           | cardQuota      | String  | O    | 3    | 할부개월 (0:일시불, 2:2개월, 3:3개월 …) |
|           | isInterestFree | Boolean | O    | -    | 상점분담무이자 여부 |
|           | cardType       | String  |      | 1    | 카드 구분 (credit:신용, check:체크) |
|           | canPartCancel  | String  | O    | -    | 부분취소 가능 여부 |
|           | acquCardCode   | String  | O    | 3    | 매입카드사코드 |
|           | acquCardName   | String  | O    | 100  | 매입카드사명 |

<br>

### 현금영수증 (Array, nullable)

| Parameter    |             | Type    | 필수 | Byte | 설명 |
|:------------:|:-----------:|:-------:|:----:|:----:|:-----|
| cashReceipts |             | Array   |      |      | 현금영수증 발급정보<br>NaverPay-포인트, 가상계좌 입금건에서 제공<br>부분취소시 2건 이상 존재 가능 |
|              | receiptTid  | String  | O    | 30   | 현금영수증 TID |
|              | orgTid      | String  | O    | 30   | 연관된 원 승인/취소 거래 TID |
|              | status      | String  | O    | 20   | 발급진행 상태<br>issued / issueFailed / cancelled / cancelFailed 등 |
|              | amount      | Integer | O    | 12   | 현금영수증 발행 총금액 |
|              | taxFreeAmt  | Integer | O    | 12   | 면세금액 |
|              | receiptType | String  | O    | 20   | individual: 개인 소득공제용 / company: 사업자 지출증빙용 |
|              | issueNo     | String  | O    | 30   | 현금영수증 국세청 발행번호 |
|              | receiptUrl  | String  | O    | 200  | 현금영수증 매출전표 확인 URL |

<br>

### 계좌이체 (Object, nullable)

| Parameter |          | Type   | 필수 | Byte | 설명 |
|:---------:|:--------:|:------:|:----:|:----:|:-----|
| bank      |          | Object |      |      | 은행 정보 |
|           | bankCode | String | O    | 3    | 결제은행코드 ([은행코드 참조](https://github.com/nicepayments/nicepay-manual/wiki/code#은행코드)) |
|           | bankName | String | O    | 20   | 결제은행명 (euc-kr) |

<br>

### 가상계좌 (Object, nullable)

| Parameter |              | Type   | 필수 | Byte | 설명 |
|:---------:|:------------:|:------:|:----:|:----:|:-----|
| vbank     |              | Object |      |      | 가상계좌 정보 |
|           | vbankCode    | String | O    | 3    | 입금받을 가상계좌 은행코드 |
|           | vbankName    | String | O    | 20   | 입금받을 가상계좌 은행명 |
|           | vbankNumber  | String | O    | 20   | 입금받을 가상계좌 번호 |
|           | vbankExpDate | String | O    | -    | 가상계좌 입금 만료일 (ISO 8601) |
|           | vbankHolder  | String | O    | 40   | 입금받을 가상계좌 예금주명 |
