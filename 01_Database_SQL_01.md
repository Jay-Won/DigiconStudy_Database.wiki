# SQL
SQL (Structured Query Language) : DB를 제어하는 언어. 다른 메이커 98.99% 비슷. 문장의 끝은 세미콜론(;)으로

이클립스에서 오라클 DB 기본 실행 : windows->show views->others 에서 data source explorer켜고 만들어둔 오라클 실행(비밀번호 입력)

Database에서 프로그래머의 목표 : 데이터의 CRUD(Create, Read, Update, Delete)

## sql1.sql 프로젝트 내용 ---------------    
### 1. 테이블 만들기는 다음과 같은 형태로 :
```Javascript
create table 테이블 이름(
    필드네임 자료형(자료 길이),
    필드네임 자료형(자료 길이),     (<<-콤마 잊지 말기)
    ...
);  
```
이런식으로 만들면, 밑에 SQL Result에서 조회 가능(하기의 select기능 사용)     
※varchar 자료형 만들 때, 가변인수니까 자료형 길이 넉넉하게 줘라.

### 1.1 자료형의 종류     
(1)문자형 :      
1. char(length) : 자료 길이 변하지 않음. 불변인수  
2. varchar(length) : 자료 길이가 입력된 수치에 맞춰 변함. 가변인수

(2)숫자형 :     
1. number(length) <- 정수
2. number(length,length) <- 소수

### 2. 데이터 삽입 하는 방법
```Javascript
   insert into 테이블 이름 values(파라미터 순서대로a,b,c,d.....)
```
기본적으로 위의 모양대로. 
```Javascript
   단, 
   insert into student (s_kor, s_math, s_eng, s_age, s_name)
   values(10,25,20,55,'이름'); --<-이런식으로 하려면, 이렇게 위쪽 괄호 내 순서에 맞춰서 넣어야 함. 
                                                      넣는 자료가 괄호 내 순서의 자료형과 안맞으면 에러남.(sql 프로젝트1 참조)
```
※데이터 입력 시, 예를 들어 column은 5개인데 입력되는 자료는 4개라면 하나는 Null처리가 됨. null을 사용할 이유가 없다, 그러니까
기본적으로 테이블 만들 때, 자료 길이 다음에 옵션을 사용한다     
e.g.      
```Javascript
create table 테이블 이름(
    필드 네임 자료형(자료 길이)옵션, <- 이러한 형태로.
);  
```
### 2.1 옵션의 종류 : 
(1)not null : 필드값이 입력되지 않더라도 null처리 하지 않음. 아예 데이터 입력시 fail처리 해버림. null은 좋을게 없는 놈이니까 이 옵션은 테이블 생성시 기본 옵션이라고 생각하자.        
(2)primary key : not null 기능이 기본적으로 포함되어있고, 중복 불허 기능도 들어가있음. 그 테이블을 대표하는 값. Hence, 테이블 하나에는 pk하나가 같이 있는게 좋다. <- 프로젝트 내용을 예를 들면, name이 중복되고, 혹은 다른 기타 내용도 중복되어 자료가 뭐가뭔지 구분하기 어려울 때 반드시 필요함.

### 3 DB 내용 조회
select 필드네임 from 테이블 이름;



