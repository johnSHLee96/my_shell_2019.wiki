# echo.c 코드 설명
인자를 그대로 쉘에 출력해주는 명령어

    for(i=1; i<argc; i++){
        printf("%s ",argv[i]);
    }
    printf("\n");

![my_shell_echo](https://user-images.githubusercontent.com/17093142/56859746-177eb180-69ca-11e9-91b7-187ea65cc606.png)
<echo 실행 예시>