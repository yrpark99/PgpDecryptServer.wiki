Web 서버에서 업로드한 PGP 파일을 decrypt하여 다운로드하는 간단한 웹 서버를 Go 언어로 구현해 보았다.  
로그인 인증은 session-based auth 방식을 사용하였고 (세션 유지 시간은 1시간으로 세팅함), Go 언어의 Web framework 중의 하나인 Gin을 사용하였다.  
HTTP 및 HTTPS에서 테스트하였다.
