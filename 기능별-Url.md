# LoginController
**기능        Method   url**
* 회원가입    <post>   /bbgg/signup
* 로그인      <post>   /bbgg/login
* 로그아웃    <Get>    /bbgg/logout

# Sessionstatuscontroller
**기능              Method   url**
* 세션 유효값 확인   <Get>   /sessioninfo

# GpsController
**기능               Method   url**
* 위,경도 저장        <Post>   /gps/save
* 저장된 값 가져오기   <Get>   /gps/mark
* 회원 별 방문한 동 반환 <Get> /gps/visited_place

# coordController
**기능               Method   url**

경계 데이터 로드     <GET>    /api/vworld/req/data

# RecommendController
**기능               Method   url**

경계 데이터 로드     <Post>    /bbgg/placesave