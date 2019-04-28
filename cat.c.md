# cat.c 코드 설명
인자로 받은 파일을 쉘에 프린트해주는 명령어. 여러 파일을 인자로 받으면 순서대로 쉘에 프린트한다.

![my_shell_cat](https://user-images.githubusercontent.com/17093142/56859690-7b54aa80-69c9-11e9-9f89-c017f1ae096c.png)
<cat 실행 예시>

    for(i=1;i<argc;i++){
        FILE *f;
	int c;
	
	f = fopen(argv[i], "r");
	if(!f){
            perror(argv[i]);
	    exit(1);
	}
	while((c=fgetc(f))!=EOF){
	    if(putchar(c)<0) exit(1);
	}
	fclose(f);
    }
    exit(0);

입력받은 파일들을 반복적으로 열어서 EOF가 나올 때까지 char 단위로 읽어서 print한다.