# ls.c 코드 설명
디렉토리가 가지고 있는 파일들을 출력하는 함수. 디렉토리를 입력하지 않으면 현재 디렉토리가 출력된다.

-a 옵션 구현 완료.
-a : 숨겨진 파일도 모두 출력한다.(ex: ., .., .git)

![my_shell_ls](https://user-images.githubusercontent.com/17093142/56859763-4f85f480-69ca-11e9-856a-2fba54feaeaa.png)
<ls 실행 예시>

    
    // option token
    j = argc;
    for(i=1;i<argc;i++){
        if(argv[i][0] == '-'){
	    strtok(argv[i], "-");
	    strcat(opt, argv[i]);
	    argv[i] = NULL;
	    j--;
	}
    }

옵션 부분을 먼저 추출한다.

    // ls Current directory
    if(j==1){
        do_ls(".", opt);
    }
    // ls another directory
    else{
        for(i=1;i<j;i++){
            do_ls(argv[i], opt);
        }
    }	

디렉토리가 입력되지 않으면 ".", 즉 현재 디렉토리를 인자로 함수를 실행한다.

디렉토리가 입력이 되면 for문을 이용해 반복적으로 함수를 실행한다.

    // ls function
static void do_ls(char* path, char *opt){
    DIR *d;
    struct dirent *ent;
    int opt_a=0;
    
    // option 'a'
    if(strchr(opt, 'a')){
        opt_a = 1;
    }

    d = opendir(path);
    if(!d){
        perror(path);
	exit(1);
    }
    
    while(ent = readdir(d)){
        if(ent->d_name[0] == '.' && opt_a == 0){
	    continue;
	}
	printf("%-15s ", ent->d_name);
    }
    
    printf("\n");
    closedir(d);
}

디렉토리 경로와 옵션을 인자로 받는다.

a 옵션이 활성화되어있으면 숨겨진 파일도 모두 출력한다.

