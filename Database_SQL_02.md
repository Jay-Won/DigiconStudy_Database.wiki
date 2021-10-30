# SQL project 2~4

## sql project2
프로젝트 1의 자료형에, date 자료형 추가.
* sysdate : 현재 시간 날짜 (java : Date)
* 특정 시간 날짜 :
* to_date('값', '패턴')
* YYYY MM DD HH : MI : SS
e.g.
```Javascript
insert into SNACK values (3, '꼬깔콘', '롯데', 70.5, 1300, 
				to_date('2021-12-01','YYYY-MM-DD'));
```
이런 식으로 date자료 입력 가능

## sql project3
### Sequence 기능.
private key 등에서, 자동으로 숫자를 하나씩 올리는 기능.
```Javascript
create sequence 시퀀스명;
create sequence snack_seq;
-- 시퀀스명.nextval 로 사용. <- nextval 얘가 하나씩 늘려줌. 아래의 예시 참조
insert into SNACK values (snack_seq.nextval, '양파링', '농심', 60, 1000, sysdate);
```

## sql project 4 - SELECT(중요!)
* 데이터베이스를 검색하는 기능. 기본적으로, 다음과 같은 형식으로 사용 :       
select 필드명,필드명,필드명...(확인하고싶은 필드 전부 우선 쓰기) from 테이블명

* 필드명이 맘에 안들면 as XXX 해서 바꿀 수 있음.          
e.g.) select s_name, s_maker as jejosa, s_price, s_exp from snack;

* select 기능 내에서 여러가지 기능을 사용하거나 계산식을 사용할 수 있음.            
e.g. test : 전체 과자 이름, 제조사, 가격, g당 얼마(s_g로 표기)       
->select s_name, s_maker, s_price, round(s_price/s_weight) as s_g from snack; -- round 로 감싸서 반올림처리도 가능.

* 위 예시들은 행(레코드) 단위 계산이었고, 열 단위 계산을 하려면 오라클에 내장된 통계함수를 사용할 수 있음.         
e.g. max, min, sum, avg, count, ...
e.g. 가격의 평균을 구하고 싶으면, select avg(s_price) from snack; <- 이런식으로 사용 가능.

* ★중요★ 어떤 놈을 찾는지(=특정한 조건을 걸어서 찾을 때)는 where 기능 사용.            
select s_name, s_price          
from snack             
where s_maker = '농심';           
위와 같은 방식으로, 메이커가 농심인 데이터만 픽해서 표시 가능.

* 문자열 검색 기능.          
'%ㅋ' : ㅋ로 끝나는거           
'ㅋ&' : ㅋ로 시작하는거         
'&ㅋ&' : ㅋ가 있는거( = ㅋ를 포함하는거)            

예시 : -- 깡 으로 끝나는 시리즈 과자의 이름, 가격        
```Javascript  
select s_name, s_price          
from snack       
where s_name like '%깡';  <- 문자열 조건을 걸어서 찾을 땐, 이퀄(=)이 아니라 like를 써줘야함    
```
          

* Subquery(쿼리 속의 쿼리)
EXAMPLE ) 제일 비싼 과자를 찾는 과정.

select s_name, s_maker, s_price           
from snack            
where s_price = max(s_price);         
이런식으로 했을 시, 등호/부등호 안에 또 다른 (s_price)를 넣을 수 없음. fail 뜸.

그러므로, 우선적으로 "제일 비싼"이라는 조건을 찾는 기능을 짠 다음, 그걸 저 등호 안에 다시 넣어줌.        
-- 제일 비싼           
select max(s_price)           
from snack             

이 녀석을,

-- 제일 비싼 과자(이름, 제조사, 가격)
```Javascript 
select s_name, s_maker, s_price
from snack
where s_price = (                     <- 이 부분에 넣어준 것.
	select max(s_price)
	from snack
	);
```
이런식으로 넣어주는 것으로 해결 가능.

* 정렬 기능 - order by 컬럼(필드명)	decs(역순, 내림차순). order by 기능은 기본적으로 오름차순 디폴트이기때문에 acs(오름차순)은 생략가능.      
```Javascript 
e.g. ) 과자 전체 이름순으로 정렬
select * from snack
where s_maker = '해태'
order by s_name;
```
이런 식으로 사용.





