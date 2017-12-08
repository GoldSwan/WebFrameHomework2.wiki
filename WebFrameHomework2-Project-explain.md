# Welcome to the WebFrameHomework2 wiki!

## WebFrameHomework2 Project explain

## <홈페이지 접속>

  처음 홈페이지를 접속하면 springSecurityFilter를 이용해 MYSQL에 저장된 인증자 ID와 비밀번호가 일치해야 접속이 가능하도록 구현했습니다. isAuthenticated()를 통해 인증만 하면 접속이 가능하도록 했습니다.

## <학기별 이수 학점 조회>

  학기별 이수 학점 조회 페이지는 컨트롤러에서 @RequestMapping("/courses") 할 때 CourseService에서 MakeSplitCourseBySemesters()
메소드를 통해 학기별 이수 학점 조회를 보여주기 위한 splitCourseBySemesters라는 모델을 만들었습니다. 이 모델을 통해 courses.jsp 페이지에 테이블로 보여줬습니다.
  링크는 컨트롤러에서 @RequestMapping("/detailcourse") 할 때 DB내에서 테이블의 해당 년도, 학기와 일치하는 레이블만 뽑아내어 detailCourses라는 모델을 만들어 detailcourse.jsp에 보여줬습니다.

<이수 구분별 학점 조회>

  이수 구분별 학점 조회 페이지는 컨트롤러에서 @RequestMapping("divisioncourse") 할 때 "구분"(교필,일교,전기,핵교A,핵교B,전선,자율,인재)값을 기준으로 총점도 계산하여 DB내의 레이블을 값들을 splitGrades 모델에 저장하여 divisioncourse.jsp에서 테이블로 보여줬습니다.

## <수강 신청 하기>

  수강 신청 하기 페이지는 컨트롤러에서 @RequestMapping("/createcourse") 할 때 course 모델을 createcourse로 전송해줍니다. 그 후
createcourse.jsp에서 submit을 통해 입력한 값을 course 모델을 통해 전송하면 컨트롤러가 @RequestMapping("/docreate")할 때 Course클래스에서 hibernate-validator 어노테이션이 설정된 변수들에게 에러가 발생하면 에러 메세지를 출력해주고 다시 createcourse.jsp로 리턴, 에러가 발생하지 않으면 DB내에 입력정보를 저장하고 coursecreated.jsp로 리턴하게 구현했습니다.

## <수강 신청 조회>

  수강 신청 조회 페이지는 컨트롤러가 @RequestMapping("/newcourses") 할 때 학기별 이수 학점 조회의 링크와 같이 2018년 1학기 에 해당되는 DB레이블을 뽑아내어 newcourses모델을 newcourses.jsp로 보내줘서 이를 테이블로 표현할 수 있도록 했습니다.

## <추가 설명>

  jsp 페이지와 css는 동영상에서 만든 helloSpringMVC 프로젝트를 참고,응용하여 만들었습니다. 웹페이지에서 전송한 값을 DB에 전송할 때 한글이 깨지는 경우가 생겨서 encodingFilter를 통해 인코딩후 올바른 한글값이 저장될 수 있도록 구현했습니다.