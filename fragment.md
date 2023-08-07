## 소개
여러 페이지에 중복되어 쓰이는 부분을 fragment로 만들고 각각의 페이지에 독립적으로 로드하여 <br>
코드의 중복을 줄이고 성능을 향상시키며 관리/업데이트에 용이하게 만들었습니다.

## header
Session의 userNumber 혹은 companyNumber가 존재 할 경우 <br>
로그인/회원가입은 보이지 않고 로그아웃이 보이게 설정 하였습니다.

![KakaoTalk_Snapshot_20230803_131422](https://github.com/ijaeu/mealme/assets/126428545/10d3e8a2-50a3-4e4d-b931-e23575fad561)

<details>
<summary>상세코드</summary>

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

## sidebar
![sidebar](https://github.com/ijaeu/mealme/assets/126428545/39062dce-d3a8-4b10-ab14-519fc91804ed)

## quick manu
![quickmanu](https://github.com/ijaeu/mealme/assets/126428545/73a3c319-5512-4057-b08a-1d879924a910)

## footer
![KakaoTalk_Snapshot_20230803_131513](https://github.com/ijaeu/mealme/assets/126428545/0c31f69c-b04d-4c71-99a8-01f9ab793b48)
