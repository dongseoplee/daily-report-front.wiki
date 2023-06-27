Welcome to the daily-report-front wiki!
### 2023-06-14
* 글쓰기 페이지 제작(제목, 내용) DB 연동 확인, 추후 이미지 업로드 구현 예정 (완료)

### 2023-06-15
* 이미지 업로드 구현 완료 (DB에 CLOB)으로 저장, 사진 업로드가 없는 경우 프로젝트 폴더에 저장된 대체 이미지로 구현 예정 (완료)

### 2023-06-16
* 업로드 된 사진이 없는 경우 default image 사용
* 게시글 내용 입력 textfield 가운데 정렬
* 댓글 입력 구현 완료

### 2023-06-20
* 회원가입 페이지 제작 (정규표현식으로 validation 구현)
* `post할때 formData 형식으로 post해야 백엔드에서 받을 수 있다.`

### 2023-06-26
* login post의 response로 jwt 받음 
* jwt payload에 email 정보 들어있는지 decode 해보기

### 2023-06-27
* jwt payload에 email 정보 들어있는지 decode 하여 확인 완료
* 댓글 입력, 게시판 작성, 카드 리스트 등 username을 email 정보로 수정