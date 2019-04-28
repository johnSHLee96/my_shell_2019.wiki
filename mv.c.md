# mv.c 코드 설명
첫번째 인자를 이름으로 가진 파일의 이름을 두번째 인자로 변경하는 명령어.

![my_shell_mv](https://user-images.githubusercontent.com/17093142/56859867-a6d89480-69cb-11e9-8c4f-1ef0e821212f.png)
<mv 실행 예시>

    if(rename(argv[1], argv[2])<0){
		perror(argv[1]);
		exit(1);
	}

rename 함수를 이용해 구현했다.