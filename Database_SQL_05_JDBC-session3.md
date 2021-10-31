# JDBC Session 3

## JDBC Project 5
이전 강의에서 배운 JDBC의 내용 전체적으로 복습하는 파트.
추가되는 내용만 기술함.

### 1. ConnectionMain 
```Javascript
String url = "jdbc:oracle:thin:@localhost:1521:xe";
```
위의 방식으로 DB서버에 연결할 때, 과거에는 주소를 보고 연결할 DB메이커를 판단했었음. 하지만 지금은 자동으로 메이커에 맞는 드라이버를 찾아 구동해줌.

### 2. SelectMain
* 기본적으로, 어떤 DB이든 사용하려면 일단 Connection해야하므로 ConnectionMain에서 가져오기.
```Javascript
기억해야 할 부분.
ResultSet rs = pstmt.executeQuery();
ResultSet, executeQuery() 기능은, select에서만 사용함. 나머지 CUD에서는 executeUpdate() 사용.
```
* rs.get자료형("컬럼") : 현재 화살표 위치의 컬럼 값 가져오기. 이런식으로 사용:
```Javascript
System.out.println(rs.getString("d_name"));
```

### 3. InsertMain
* 데이터 "입력"이니까, 당연히 Scanner 사용해야겠다.
```Javascript
		Scanner kbd = new Scanner(System.in);
		
		String url = "jdbc:oracle:thin:@localhost:1521:xe";
Point 1 >>>>>>>	String sql = "insert into db_test values(db_test_seq.nextval, ?, ?)";
		
		// 연결
		Connection con = DriverManager.getConnection(url, "c##js", "js");
		System.out.println("연결 성공.");
		
Point 4 >>>>>>> System.out.println("이름을 입력하세요");
		String name = kbd.next();
		System.out.println("나이를 입력하세요");
		int age = kbd.nextInt();
		
		
		PreparedStatement pstmt = con.prepareStatement(sql);
Point 2 >>>>>>>	pstmt.setString(1, name);
		pstmt.setInt(2, age);
		
		int row = pstmt.executeUpdate(); // <-영향받은 row가 1이면 있는거.          //CUD		R(Select)만 executeQuery() 사용.
		
Point 3 >>>>>>>	if(row == 1) {
			System.out.println("등록 성공.");
		}else {
			System.out.println("등록 실패.");
		}

		
Point 5 >>>>>>> pstmt.close();
		con.close();
```
Point 1 -> sql의 insert into 테이블명 values (XXX,XXX,XXX...)사용. 물음표 사용해서 Point2에서 편하게 입력가능. 이전 강의 내용 참조.               
Point 2 -> Point1번에 이어지는.              
Point 3 -> 입력에 영향받는 행이 한 행일때만 등록 성공. 즉, 두개 이상이 영향받는 경우엔 등록 실패가 떠버리므로, 여러개의 행에 영향을 미칠 수 도 있는 경우에는              
if(row == 1)의 형태로 사용하는 방법도 있다.
Point 4 -> 스캐너로 받아서 입력.
Point 5 -> 역순으로 지우는거 까먹지 말기. 이후에는 언급 NO

### 4. DeleteMain 1~3
* 전체 내용은 DeleteMain 실제 클래스 내용 참조하기.
1. DeleteMain 1
```Javascript
String sql = "delete db_test where d_name = ?";
```
sql의 delete 테이블명 where 필드명 사용해서 지울 수 있음.

2. DeleteMain 2
DeleteMain 1에서, 사람 이름 대신에 pk번호를 받아서 지우는 간단한 변경. "d_name" 대신 "d_no"를, String 대신 int를 사용하면 복잡할 거 없음.

3. DeleteMain 3
pk번호를 포함한 리스트를 먼저 띄우고, 번호를 받아서 지우도록 하는 것. 즉, select와 delete의 병합이라고 생각하면 됨.

```Javascript
		Scanner kbd = new Scanner(System.in);
		
		String url = "jdbc:oracle:thin:@localhost:1521:xe";
		
		
		String sql = "select * from db_test";
		String sql2 = "delete db_test where d_no = ?";
		
		// 연결
		Connection con = DriverManager.getConnection(url, "c##js", "js");
		System.out.println("연결 성공.");
		
		
		
Point 1 >>>>>>>	PreparedStatement pstmt = con.prepareStatement(sql);
		
Point 2 >>>>>>>	ResultSet rs = pstmt.executeQuery();
		
Point 3 >>>>>>>	while (rs.next()) {
			System.out.println(rs.getInt("d_no") + " / " + rs.getString("d_name") + " / " + rs.getInt("d_age"));
			System.out.println("-------------");
		}		
		
		
		System.out.println("삭제할 사람 번호를 입력하세요");
		int no = kbd.nextInt();
		
Point 4 >>>>>>>	pstmt = con.prepareStatement(sql2);		
	        pstmt.setInt(1, no);					
		
		int row = pstmt.executeUpdate(); 
		
		if(row == 1) {
			System.out.println("삭제 성공");
		}else {
			System.out.println("삭제 실패.");
		}

		
		pstmt.close();
		con.close();
```
* Point 1 ~ 3 -> 우선 Select기능을 넣어줘야 하므로, select기능이 pstmt를 먹는다고 보면 된다. ResultSet은 당연히 사용되는. 포인트3에서, "d_no"를 추가해준다.          
* Point 4(중요) -> 기존에 pstmt에 sql이 들어있고, delete구문은 sql2니까 pstmt에 sql2를 새로 넣어줘야함. 단, preparedStatement pstmt2 = con.... 방식으로 pstmt2를 새로 만들어도 가능.

### 5. UpdateMain
* 테이블 내 데이터를 수정하는 기능. 다음과 같이 sql의 update 테이블명 set 필드명 where 필드명(조건) 사용.
```Javascript
	String sql = "update db_test set d_age = ? where d_name = ?";
```
위와 같이, sql 내에서 ?를 사용했으므로, 아래에서 prepared statement를 활용해서 다음과 같이 진행하면 됨.
```Javascript
		// 연결
		Connection con = DriverManager.getConnection(url, "c##js", "js");
		System.out.println("연결 성공.");
		
Point 1 >>>>>>>	// 나이를 수정 하고싶은 사람 이름.
		System.out.println("나이를 수정 하고싶은 사람 이름");
		String name = kbd.next();
		// 몇 살로 수정할까요?
		System.out.println("몇 살로 수정할까요?");
		int age = kbd.nextInt();
		
Point 2 >>>>>>>	PreparedStatement pstmt = con.prepareStatement(sql);
		pstmt.setInt(1, age);
		pstmt.setString(2, name);
		
Point 3 >>>>>>>	if(pstmt.executeUpdate() >= 1) {
			System.out.println("수정 완료!");
		}
```
* Point 1 -> sql 내의 조건(name, 누구 바꿀지)을 먼저 확정해주고, 그 이후에 바꿀 내용(나이 변경)을 넣어줌.
* Point 2 -> pstmt 사용해서 물음표에 넣어주기.
* Point 3 -> 이름이 같은 경우 여러명이 변경될 수 있으니까, == 1 (한명만 바뀌는거) 가 아니라 >=1 (한명 이상 바뀌는거) 일때 수정완료 뜰 수 있게 설정할 수 있음.

* +마지막에 역순으로 닫아주는거 까먹지 말기.