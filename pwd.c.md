# pwd.c 실행 예시
현재 작업 디렉토리를 출력해주는 명령어.


![my_shell_pwd](https://user-images.githubusercontent.com/17093142/56859889-e0110480-69cb-11e9-84e4-738fbe4f0683.png)
<pwd 실행 예시>


    printf("%s\n", getcwd(buf, BUF_MAX));

getcwd 함수를 이용해 구현했다.
