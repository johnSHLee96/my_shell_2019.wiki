# mkdir.c 코드 설명
인자를 이름으로 갖는 디렉토리를 만드는 명령어.

![my_shell_mkdir](https://user-images.githubusercontent.com/17093142/56859809-fcf90800-69ca-11e9-9402-5ba64b31bbc6.png)
<mkdir 실행 예시>

    //바로 만들수 있는 경우
    if (mkdir(path, 0777) == 0) {
        return;
    }

바로 만들수 있는 경우에 0777 권한을 주고 디렉토리를 만든다.

    //이미 해당 이름을 가진 파일이 있어서 디렉토리 생성이 물가능한 경우
    if (errno == EEXIST) {
        struct stat st;
        if (stat(path, &st) < 0) die("stat");
        if (!S_ISDIR(st.st_mode)) {
            fprintf(stderr, "file exists but is not a directory: %s\n", path);
            exit(1);
        }
        return;
    }

이미 해당 이름을 가진 파일이 있을 때는 생성하지 않는다.

    //상위 디렉토리 생성이 필요한 경우
    else if (errno == ENOENT) {
        char *parent_path = strdup(path);
        if (!parent_path) die("strdup");

        char *last = parent_path + strlen(parent_path) - 1;
        while (*last == '/' && last != parent_path) {
            *last-- = '\0';
        }

        if (strcmp(parent_path, "/") == 0) {
            fprintf(stderr, "error: root directory is not a directory???\n");
            exit(1);
        }

        char *sep = strrchr(parent_path, '/');
        if (!sep) {
            fprintf(stderr, "error: current directory is not a directory???\n");
            exit(1);
        }
        else if (sep == parent_path) {
            fprintf(stderr, "error: root directory is not a directory???\n");
            exit(1);
        }
        *sep = '\0';

        make_path(parent_path);
        if (mkdir(path, 0777) < 0) die(path);
        return;
    }

입력을 "/a/b/c"와 같이 받았을 때, 상위 디렉토리 생성이 필요하므로 위와 같이 구현했다.
자른 parent_path를 인자로 make_path를 재귀적으로 실행해서 하나씩 생성한다.

