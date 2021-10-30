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
-- 시퀀스명.nextval 로 사용. 아래의 예시 참조
insert into SNACK values (snack_seq.nextval, '양파링', '농심', 60, 1000, sysdate);
```


