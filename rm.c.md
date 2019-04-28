# rm.c 코드 설명
인자를 이름으로 가진 파일을 삭제하는 명령어.



    for(i=0; i<argc; i++){
		if(unlink(argv[i])<0){
			perror(argv[i]);
			exit(1);
		}
	}

unlink를 반복적으로 실행해 여러 인자를 받더라도 삭제하도록 구현했다.
