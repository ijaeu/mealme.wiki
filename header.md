## 소개
여러 페이지에 중복되어 쓰이는 부분을 fragment로 만들고 각각의 페이지에 독립적으로 로드하여 <br>
코드의 중복을 줄이고 성능을 향상시키며 관리/업데이트에 용이하게 만들었습니다.

## header
Session의 userNumber 혹은 companyNumber가 존재 할 경우 <br>
타임리프의 if 문법을 사용하여 <br>
로그인/회원가입은 보이지 않고 로그아웃이 보이게 설정 하였습니다.

![KakaoTalk_Snapshot_20230803_131422](https://github.com/ijaeu/mealme/assets/126428545/10d3e8a2-50a3-4e4d-b931-e23575fad561)

<details>
<summary>haeder1.html</summary>

```java
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
  <meta charset="UTF-8" />
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>header</title>
</head>
<body>
<header class="header1" th:fragment="header1">
  <div class="header-container">
    <!-- 로그인/회원가입/로그아웃 -->
    <div class="login-container">
      <div class="login-box" th:if="${session.userNumber == null and session.companyNumber == null}">
        <ul>
          <li>
            <a th:href="@{/user/login}">로그인</a>
          </li>
          <li>
            <a th:href="@{/user/userOrCompany}">회원가입</a>
          </li>
        </ul>
      </div>
      <div class="login-box" th:unless="${session.userNumber == null and session.companyNumber == null}">
        <ul>
          <li>
            <a th:href="@{/user/logout}">로그아웃</a>
          </li>
        </ul>
      </div>
    </div>
    <div class="logo-container">
      <div class="logo-box">
        <!-- 메인페이지로 이동처리 -->
        <a th:href="@{/user/index}">
          <!-- 로고 img -->
          <img th:src="@{/img/mealMeLogo.png}" alt="" />
        </a>
      </div>
    </div>
  </div>
</header>
</body>
</html>

```
</details>