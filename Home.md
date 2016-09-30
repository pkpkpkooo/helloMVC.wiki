#Hello MVC Project#
*Hello MVC는 스프링으로 제작한 mvc방식의 웹 프로젝트로 각 부분은 다음과 같이 구성되어있습니다..*

---

## 1. Model

####<a href="#1-1"> 1. Customer.java</a>
####<a href="#1-2"> 2. CustomerService.java</a>

## 2. View

####<a href="#2-1"> 1. success.jsp</a>
####<a href="#2-2">2. help.jsp</a>
####<a href="#2-3">3. loginFail.jsp</a>
####<a href="#2-4">4. loginform.jsp</a>
####<a href="#2-5">5. registerFail.jsp</a>
####<a href="#2-6">6. registerSuccess.jsp</a>
####<a href="#2-7">7. registerform.jsp</a>
####<a href="#2-8">8. error.jsp</a>
## 3. Controller

#####<a href="#3-1"> 1. DoLogin.java</a>
#####<a href="#3-2"> 2. DoRegister.java</a>
#####<a href="#3-3"> 3. Home.java</a>

---
##1.Model
####1. <a name="1-1">Customer.java</a>
회원의 정보를 구성하는 스키마를 클래스로 구현한 것 이다.<br>
회원의 아이디, 비밀번호, 이름, 성별, Email주소가 문자열 형태로 구성되어있다.

####2. <a name"2-2">CustomerService.java</a>
DB를 대신해 싱글톤 패턴을 사용해 map으로 customer의 목록을 구현하였다.<br>
customer를 추가하능기능과, 입력받은 customer의 아이디와 비밀번호를 목록과 비교해 일치하면 customer를 넘겨주는 기능이 있다.

---
##2.View
####1. <a name="2-1">success.jsp</a>
로그인이 성공됐을 시 표시되는 페이지다.
####2. <a name="2-2">help.jsp</a>
도움말을 표시하는 페이지다.
####3. <a name="2-3">loginFail.jsp</a>
로그인이 실패했을 시 표시되는 페이지다. 재시도 하거나 홈페이지로 이동할 수 있다.
####4. <a name="2-4">loginform.jsp</a>
로그인 화면이 표시되는 페이지다. 아이디와 비밀번호를 입력하고 login버튼을 누르면 로그인이 된다.
####5. <a name="2-5">registerFail.jsp</a>
회원가입 실패 시 표시되는 페이지다. 회원가입페이지나 홈페이지로 이동할 수 있다.
####6. <a name="2-6">registerSuccess.jsp</a>
회원가입 성공 시 표시되는 페이지다. 가입정보가 표시되고, 로그인 페이지나 홈페이지로 이동할 수 있다.
####7. <a name="2-7">registerform.jsp</a>
회원가입 페이지다. 회원가입에 필요한 정보를 채우고 register 버튼을 누르면 회원가입 신청이된다.
####7. <a name="2-8">error.jsp</a>
error 발생 시 표시되는 페이지 이다. 홈 페이지로 이동할 수 있다.

---
##3.Controller
####1. <a name="3-1">DoLogin.java</a>
loginform.jsp에서 일어나는 request에 대한 작업을 수행하는 servlet 이다. <br>
doPost로 아이디와 비밀번호를 전달받으면 CustomerService의 login 함수를 이용하여 customer 객체를 받아 request.setAttribute를 이용해 Success.jsp로 전달해준다. <br>
로그인 정보가 잘못되어 로그인에 실패했을 시 loginFail.jsp 페이지로 이동한다.<br>
####2. <a name="3-1">DoRegister.java</a>
registerform.jsp에서 일어나는 request에 대한 작업을 수행하는 servlet이다. <br>
doPost로 회원정보를 전달받으면 입력되지 않은 정보가 있는지를 체크하여 입력되지 않은 정보가 있을 시 페이지를 registerFail.jsp로 이동한다.<br>
모든 정보가 입력된 경우에는 customer 객체를 생성하여 회원정보를 저장한 후, CustomerService의 map에 등록한 후 registerSuccess.jsp로 페이지를 이동한다.<br>
####3. <a name="3-1">Home.java</a>
index.jsp에서 일어나는 request에 대한 작업을 수행하는 servlet 이다.<br>
전달받은 action 값을 이용해 이동할 페이지를 결정한다

--
작성자 Email : <pkpkpkooo@naver.com>