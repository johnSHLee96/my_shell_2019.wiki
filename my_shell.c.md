# my_shell.c 코드 설명

￼![my_shell_init](https://user-images.githubusercontent.com/17093142/56859661-03868000-69c9-11e9-923e-677971332f0e.png)
<실행 예시>

나만의 쉘 프로그램의 메인 코드

    while (1) {
        printf("LSH_SHELL:%s> ",getcwd(cur_dir,CMD_LEN));

while문을 이용해 반복적으로 명령어 입력 대기

    i = 0;
	args[0] = strtok(input, " \n");

        // strtok input command line
	while(args[i] != NULL){
            i++;
	    args[i] = strtok(NULL," \n");
	}

strtok함수를 이용해 입력받은 명령어를 공백 단위로 자른다. 잘린 명령어들은 args에 저장한다.

    // NULL input
        if(args[0] == NULL){
            goto no_input;
	}
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~`
    no_input:;
	free(input);
아무것도 입력이 되지 않으면 반복문의 마지막 부분으로 점프한다.

    // fork
	pid_t pid = fork();
	// fork error
	if (pid < 0){
	    perror("Fork error");
	    exit(0);
	}

        // To make Absolute path.
        strcat(tmp_dir, "/");
        args[0] = strcat(tmp_dir, args[0]);

	// child process
	if (pid == 0){
	    execv(args[0], args);
	}
	// parent process
	if (pid > 0){
	    int retval = waitpid(pid, &status, 0);
	    if (retval <= 0){
	        exit(0);
	    }
	}

fork 함수를 이용해 자식 프로세스를 생성한다.
pid 값을 이용해 자식 프로세스면 args[0]에 저장된 명령어를 실행한다.
부모 프로세스면 자식 프로세스가 끝날 때까지 기다린다.
자식 프로세스를 실행할 때, 실행 파일이 저장된 위치를 절대 경로로 넣기 위해 tmp_dir와 "/", args[0]을 strcat 함수를 이용해 합친다.
(tmp_dir에는 my_shell.c를 실행했던 초기 디렉토리 주소가 들어가있다. 이 주소에 모든 명령어 실행 파일이 있기 때문이다.)

    // exit command
	if(strcmp(args[0], "exit")==0){
            break;
	}

	// cd command
	if(strcmp(args[0], "cd")==0){
            if(chdir(args[1])==-1){
	        break;
	    }
	    continue;
	}

exit와 cd같은 간단한 명령어는 my_shell에 구현했다. 

![my_shell_cd](https://user-images.githubusercontent.com/17093142/56859673-2add4d00-69c9-11e9-8a3b-7352e5aa9fe7.png)
<cd 실행 예시>

![my_shell_exit](https://user-images.githubusercontent.com/17093142/56859676-3a5c9600-69c9-11e9-8a35-22c789cd6015.png)
<exit 실행 예시>
