<h1><a href="https://github.com/nicepayments/nicepay-manual">Home</a> </h1>

- [위키](https://github.com/nicepayments/nicepay-manual/wiki)

<h1>공통</h1>

<details>
    <summary>인증 & 승인 개념 이해하기</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/concept_auth_and_approve">인증 & 승인 개념 이해하기</a> </li>
    </ul>
</details>

<details>
    <summary>코드집</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/code">HTTP 상태코드 / 카드코드 / 은행코드 / API 응답코드</a> </li>
    </ul>
</details>

<h1>샌드박스 서비스</h1>

<details>
    <summary>이용가능 서비스</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/%EC%83%8C%EB%93%9C%EB%B0%95%EC%8A%A4-%EA%B2%B0%EC%A0%9C%EC%B0%BD">인증</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/%EC%83%8C%EB%93%9C%EB%B0%95%EC%8A%A4-API">승인 및 API</a> </li>
    </ul>
</details>

<details>
    <summary>인증 & 승인 서비스 연동하기</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/sandbox-2transaction">2Transaction 연동 (basic 인증)</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/sandbox-1transaction">1Transaction 연동</a> </li>
    </ul>
</details>


<h1>운영 서비스</h1>

<details>
    <summary>이용가능 서비스</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/%EC%9A%B4%EC%98%81-%EA%B2%B0%EC%A0%9C%EC%B0%BD">인증</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/%EC%9A%B4%EC%98%81-API">승인 및 API</a> </li>
    </ul>
</details>

<details>
    <summary>인증 & 승인 서비스 연동하기</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/real-2transaction">2Transaction 연동 (basic 인증)</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/real-1transaction">1Transaction 연동</a> </li>
    </ul>
</details>

<details>
    <summary>정기결제</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/subscribe-concept">정기결제 서비스</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/subscribe-integration">정기결제 연동 시나리오</a> </li>
    </ul>
</details>

<details>
    <summary>웹훅</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/webhook-concept">1. 웹훅 개념 & F&Q</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/webhook-management">2. 웹훅 URL 등록 및 관리</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/webhook-test">3. 웹훅 테스트 (실제 결제)</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/webhook-1transaction">4. 1 Transaction 웹훅 (이중화)</a> </li>
    </ul>
</details>


<h1>API 명세서</h1>

<details>
    <summary>공통</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-access-token.md">토큰발급</a> </li>
    </ul>
</details>

<details>
    <summary>결제창</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-client.md#%EA%B2%B0%EC%A0%9C%EC%B0%BD-client-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8">1Transaction</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EA%B2%B0%EC%A0%9C%EC%B0%BD-server-%EC%8A%B9%EC%9D%B8-%EB%AA%A8%EB%8D%B8">2Transaction</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/api-payment-window-auth">2Transaction 인증 요청 명세</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/api-payment-window-approval">2Transaction 결제 승인 요청 명세</a> </li>
    </ul>
</details>

<details>
    <summary>승인</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-window-server.md#%EC%8A%B9%EC%9D%B8">결제</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/api-cancel">취소</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/api-net-cancel">망취소 - orderId</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/status-transaction.md#%EA%B1%B0%EB%9E%98%EC%A1%B0%ED%9A%8Ctid-%ED%99%9C%EC%9A%A9">거래조회 - tid</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/status-transaction.md#%EA%B1%B0%EB%9E%98%EC%A1%B0%ED%9A%8Corderid-%ED%99%9C%EC%9A%A9">거래조회 - orderId</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/wiki/api-check-amount">승인금액검증</a> </li>
    </ul>
</details>

<details>
    <summary>체크아웃(출시 전)</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-create.md">체크아웃 발급</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-pay-and-approve.md">체크아웃 결제(1 Transaction)</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-expire.md">체크아웃 만료</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-status-retrieve.md">체크아웃 상태조회</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-transaction-retrieve.md">체크아웃 거래조회</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/checkout/checkout-transaction-cancel.md">체크아웃 거래취소</a> </li>
    </ul>
</details>

<details>
    <summary>정기결제</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%EB%A7%81-%EA%B2%B0%EC%A0%9C%EC%B0%BD-%ED%98%B8%EC%B6%9C">빌링 결제창 호출</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%ED%82%A4%ED%99%95%EC%A0%95">빌키 확정</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%ED%82%A4%EC%8A%B9%EC%9D%B8">빌키 승인</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-subscribe.md#%EB%B9%8C%ED%82%A4%EC%82%AD%EC%A0%9C">발키 만료</a> </li>
    </ul>
</details>

<details>
    <summary>웹훅</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-create.md">웹훅 등록</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-retrieve.md">웹훅 조회</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-update.md">웹훅 수정</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/webhook/webhook-delete.md">웹훅 삭제</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/hook.md">웹훅 (거래통보)</a> </li>
    </ul>
</details>

<details>
    <summary>현금영수증</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-receipt.md#%ED%98%84%EA%B8%88%EC%98%81%EC%88%98%EC%A6%9D-%EB%B0%9C%EA%B8%89">현금영수증 발급</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-receipt.md#%ED%98%84%EA%B8%88%EC%98%81%EC%88%98%EC%A6%9D-%EC%A1%B0%ED%9A%8C">현금영수증 조회</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/payment-receipt.md#%ED%98%84%EA%B8%88%EC%98%81%EC%88%98%EC%A6%9D-%EC%B7%A8%EC%86%8C">현금영수증 취소 - tid</a> </li>
    </ul>
</details>

<details>
    <summary>정보</summary>
    <ul>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/status-event.md">카드 이벤트 조회</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/status-interest.md">카드 무이자 조회</a> </li>
        <li><a href="https://github.com/nicepayments/nicepay-manual/blob/main/api/status-terms.md">약관 조회</a> </li>
    </ul>
</details>
