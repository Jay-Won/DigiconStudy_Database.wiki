# JDBC?
->Java DataBase Connectivity.     
자바를 사용해서, '껍데기'를 사용해서 드라이버(ojdbc)를 통해 데이터베이스에 접근, 원하는 정보를 자바에서 불러오도록 하는 것.


### 접근하는 방법
Connection, Statement, ResultSet의 3단계 '껍데기 만들기'가 기본.         
기본적인 방식은 다음과 같다.
```Javascript
1. Driver를 로드 (객체화)
// 1. 드라이버를 로드
Class.forName("oracle.jdbc.driver.OracleDriver");
		
String url = "jdbc:oracle:thin:@localhost:1521:xe";       //<-URL : Data Source Explorer의 Property 참조.
		
// 2. 연결 객체 얻기
Connection con = DriverManager.getConnection(
		url, "c##js", "js");       //<-id & pw : Data Source Explorer의 Property 참조.
System.out.println("연결 성공");
		
// 3. 실행 도구 생성
Statement st = con.createStatement();
		
// 4. 결과 얻기
String sql = "select * from db_test";        //<-sql언어를 사용해서, db_test테이블의 데이터를 가져옴.
ResultSet rs = st.executeQuery(sql);
```

위와 같이 얻어낸 데이터를, 아래와 같은 방식으로 사용 가능.
```Javascript
	rs.next();  // <-시작시, 기본적으로 테이블의 맨 왼쪽위 공백에서 시작한다고 생각하면 됨.
                                   rs.next를 한번씩 쓸때마다 화살표가 한 행 아래로 내려감.
	String name = rs.getString("d_name");     //<-열에서 원하는 정보의 데이터 자료형에 맞춰 변수 설정해서 빼내면 편함.
	int age = rs.getInt("d_age");
        System.out.println(name);
	System.out.println(age);
```
주의 : 실제 현장에선 커넥션 가능인수에 제한이 있으므로 습관적으로 아래처럼 닫아줘야함.(=도서관 반납)
```Javascript
	rs.close();
	st.close();
	con.close();	// 껍데기를 사용한 역순으로 닫을것(rs-st-con 순)
```