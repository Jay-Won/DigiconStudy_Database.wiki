# JDBC session 2
지난 시간에 이어서 JDBC Continued.
## JDBC Project 3
-> 이전 껍데기 3종시리즈 복습. + while문 사용해서, 선택한 테이블 내에 원하는 모든 값 조회하는 방법.      
예시 : 
```Javascript
	while (rs.next()) {
		System.out.println(rs.getString("d_name"));
		System.out.println(rs.getInt("d_age"));
		System.out.println("---------");
	}
```
이런식으로 rs한번당(한 줄 내려갈때마다) 조회하고싶은 항목 조회하게 해서, rs.next를 테이블 끝날때까지 반복할 수 있음.


## JDBC Project 4.
### 드라이버 구동 방식
ojdbc 구동 방식에는, 이전에 사용했던 Build path를 사용해서 library에 접근해 추가하는 방식, 그리고      
Build path가 아닌 configure의 Maven Project에 접근해서 xml파일을 통해 접근하는 방식이 있음.

미래에는 대부분 메이븐 xml파일을 사용해서, mvnrepository의 드라이버를 긁어와서 사용하게 되겠지만, 일단 지금은 대충 그렇게 할 수 있다 정도만 알아두면 됨.

### DB 관련작업 - DB에 데이터 업데이트 하기. CRUD의 Update.

조회(Read,select)때는 executeQuery를 사용했지만, 나머지 작업(CUD)에선 executeUpdate를 사용하게 됨.
```Javascript
		// 사람의 이름, 나이 입력해서 db에 저장.
		
		Scanner kbd = new Scanner(System.in);
		
	
		String url = "jdbc:oracle:thin:@localhost:1521:xe";
		Connection con = DriverManager.getConnection(url, "c##js", "js");
		System.out.println("연결 성공!");
		
		System.out.println("이름 : ");
		String name = kbd.next();
		System.out.println("제조사 : ");
		String manu = kbd.next();
		System.out.println("무게 : ");
		double weight = kbd.nextDouble();
		System.out.println("가격 : ");
		int price = kbd.nextInt();
				
		
		Statement st = con.createStatement();
		
Point 1 >>>>>>>	String sql = "insert into snack values (snack_seq.nextval, '" + name + "','" + manu +"',"+weight+"," + price + " ,sysdate)";
		if(st.executeUpdate(sql) == 1){
			System.out.println("등록 성공.");
		}else {
			System.out.println("등록 실패.");
		}
		
		st.close();
		con.close();
```

* 기본적으로 위와 같이, Scanner를 사용해서 정보를 입력받고, point 1 부분처럼 따옴표 복잡하게 사용해서 입력할 수 있음. 하지만 복잡하니까, 
"Prepared Statement"기능을 사용하는 것이 좋다.

```Javascript
		// 사람의 이름, 나이 입력해서 db에 저장.
		
		Scanner kbd = new Scanner(System.in);
		
	
		String url = "jdbc:oracle:thin:@localhost:1521:xe";
point 1>>>>>>>	String sql = "insert into snack values (snack_seq.nextval, ?, ?, ?, ?, sysdate)";
		Connection con = DriverManager.getConnection(url, "c##js", "js");
		System.out.println("연결 성공!");
		
		System.out.println("이름 : ");
		String name = kbd.next();
		System.out.println("제조사 : ");
		String manu = kbd.next();
		System.out.println("무게 : ");
		double weight = kbd.nextDouble();
		System.out.println("가격 : ");
		int price = kbd.nextInt();
		
point 2>>>>>>>	PreparedStatement pstmt = con.prepareStatement(sql);
point 3>>>>>>>	pstmt.setString(1, name);
		pstmt.setString(2, manu);
		pstmt.setDouble(3, weight);
		pstmt.setInt(4, price);
		
point 4>>>>>>>	if(pstmt.executeUpdate() == 1){
			System.out.println("등록 성공.");
		}else {
			System.out.println("등록 실패.");
		}
		
point 5>>>>>>>  pstmt.close();
		con.close();
```
* 눈 여겨봐야할 포인트들            
point 1 -> 이런식으로 sql 변수를 만들고, 안에 입력할 변수들을 ? 로 처리해줌.             
point 2 -> 기존의 Statement st 를 지우고, PreparedStatement pstmt를 사용해줌. 이전에 사용했던 setter와 비슷한 느낌으로.            
point 3 -> pstmt.set자료형(몇번째 물음표 , 입력될 변수명); 의 형태로, 모든 변수 내용을 입력해 줌.            
point 4 -> 여기도 st 대신 pstmt 사용하고, executeUpdate안의 sql을 지워줌. why? : pstmt 자체가 이미 위의 point2 부분에서 sql을 포함하고 있으니까.            
point 5 -> 닫아주는건 st와 마찬가지로 사용한 역순으로 닫아줄 것.            