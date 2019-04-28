# chmod.c 코드 설명
파일의 권한을 변경하는 명령어. 

     mode = strtol(argv[1],NULL,8);
    for(i=2; i<argc; i++){
        if(chmod(argv[i],mode)<0){
            perror(argv[i]);
        }
    }

입력받은 인자로 파일의 권한을 변경한다.
인자 ex) 0777, 0776.... 