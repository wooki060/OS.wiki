## ***HW#1 shell 구현***
####   ***int pro(char *inp)***함수
inp에 main함수에서 입력받은 문자열을 인자로 받고, execvp함수 형식에 맞춰 파싱하고, 실행 하는 함수. 명령어 중간에 quit명령어가 있는 경우 종료시켜주기 위해 반환형 int
> 
~~~c
     char *outp[MAX_COMMAND];      //execvp함수에 넘겨줄 값을 저장하는 변수.  MAX_COMMAND는 #define으로 정의(파싱한 명령어의 최대 갯수)
     char *command,*parse;      //파싱한 문자열들을 저장하는 변수.
     int count;      //파싱한 인자개숫를 세는변수
     int pid[MAX_COMMAND],pcount;      //명령어 하나당 fork하나, 포크반환값을 저장하는변수, 갯수를 세는 변수
     pcount=0;  
     while((command = strtok_r(inp,";\n",&inp))){      //command에 inp에서 ';'를 기준으로 자른 문자열 저장, 나머지 문자열을은 inp에 다시 저장
         count=0;
         while((parse = strtok_r(command," ",&command)))      //parse에 command에서 ' '를 기준으로 자른 문자열 저장, 나머지문자열은 command에 다시 저장
             outp[count++] = parse;      //execvp함수가 이차원배열을 입력받기에 2차원배열인 outp에 저장
         outp[count] = '\0';      //마지막배열에 '\0'을 입력하여 인자가 끝낫다는 것을 알려줌
         if(strcmp(outp[count-1],"quit") == 0){      //중간에 quit명령어가 있는 경우 그전까지 실행하던 프로그램만 기다렸다 종료
             for(int i=0;i<pcount;i++) if(pid[i] > 0) wait(NULL);      //이전까지 입력된 명령어를 기다림.
             return 1;      //1을 반환하여 프로그램이 종료되야 된다는 것을 알려줌
         }
         pid[pcount] = fork();      //명령어 하나당 fork 실행, 병렬적으로 처리되어야하고 부모프로세는 모두 끝날때 까지 기다려야 하기 때문에 pid를 배열로 사용
         if(pid[pcount] < 0){      //fork가 실패한 경우
             fprintf(stdout,"fail fork\n");
         }
         else if(pid[pcount] == 0){      //자식프로세스일 경우
             if(execvp(outp[0],outp) == -1){      //execvp함수를 실행, 실패한 경우 if문 실행
                 fprintf(stdout,"%s : command not found\n",outp[0]);      //command not found 출력 후 종료
                 exit(0);
             }
         }
         pcount++;      //다음 명령어를 저장하기 위해 증가
     }
     int stat;      //wait의 인자값으로 비정상 정상종료인지 확인하는 변수.
     for(int i=0;i<pcount;i++){      //실행시킨 모든 자식프로세서들이 끝날 때 까지 기다려줌
         if(pid[i] > 0){      //pid가 0보다 크면 자식프로세스가 아직 끝나지 않았음.
             wait(&stat);      //끝날 때 까지 기다려줌
             if(stat != 0) fprintf(stdout,"wait error number is %d\n",pid[i]);      //비정상 종료된 경우 err메세지와 비정상종료된 프로세스 번호 출력
         }
     }
     return 0;
~~~
 * **strtok_r(char *, const char *delim, char *)** : 문자열에서 delimeter를 기준으로 파싱하여 반환해주고 지정한 배열에 파싱하고 남은 문자열을 저장해주는 함수.strtok와 다르게 char *포인터로 할당된 유저 포인터를 사용하기 때문에 (원래배열을 지정하여 원래배열에 나머지 문자열 반환) strtok에 비해 쓸모없는 선언을 줄여줘서 효율적.
 * **execvp(const char *, const char * const*)** : 2차원배열을 인자로 가지고, 첫번째 배열에는 명령어를, 그 뒤로는 명령어에 대한 인자들, 마지막으로 '\0'로 끝나는 지점을 알려주면 시스템함수를 실행시켜 출력해줌.
 * **strcmp(char *,char *)** : 문자열 두개를 비교하여 주는 함수. char * 대신 ""로 직접입력해서 원하는 문자열과 비교함.
 * pid를 배열로 사용한 이유 : wait가 비정상 종료된 경우 몇 번째 명령어(fork)가 비정상 종료된 것이지 알려주기 위해 배열로 사용하여 하나하나 확인해줌.

####  **void main(int argc, char *argv[])**함수
inp배열에 명령어를 입력받고, pro함수로 넘겨주는 함수.  interactive모드와 batch모드를 구분하여 입력을 다른 방식으로 처리.
>
~~~c
  int main(int argc, char *argv[]){
      char inp[MAX_STRING];      //입력받은 값을 저장하는 변수.  MAX_STRING 은 #define으로 정의(한줄에 입력받는 문자열의 최대길이)
      if(argc == 1){      //인자값이 없을경우 interactive모드
          while(1){      //prompt>를 출력 후 입력받아야 하기 때문에 while문 안에서 종료조건 확인
              fprintf(stdout,"prompt> ");
              if(fgets(inp, MAX_COMMAND-1, stdin) == 0) break;      //입력받는데 실패하거나 입력이 종료(EOF, Cntl+D 등)되면 while문 종료
              if(strcmp(inp,"quit\n") == 0) break;      //quit명령어가 입력될 경우 종료
              if(pro(inp) == 1) break;      //inp에 받은 입력값을 인자로 넘겨 pro함수를 실행하고 반환값이 1(명령어 중간에 quit명령어가 있는 경우)인 경우 종료.
          }
      }
      else if(argc == 2){      //인자값이 존재하는 경우 batch모드
          FILE *fp;      //파일일출력 변수
          if(!(fp= fopen(argv[1],"r")))      //파일입출력 선언. 실패 시 존재하지 않는 파일 이므로 종료.
              fprintf(stdout,"%s is not exist\n",argv[1]);
          else{
              while(fgets(inp,MAX_COMMAND-1,fp) != 0){      //파일의 모든값을 읽을 때 까지 while문 반복
                  fprintf(stdout,"%s",inp);      //명령어 출력.
                  if(pro(inp)==1) break;      //inp에 받은 입력값을 인자로 넘겨 pro함수를 실행하고 반환값이 1(명령어 중간에 quit명령어가 있는 경우)인 경우 종료.
              }
          }
      }
      else fprintf(stdout,"you must input one file name\n");      //두개 이상의 파일명이 입력된 경우 종료.
      exit(0);
    }
~~~
 * **fgets(char *str, int num, File *stream)** : str변수에 최대num길이 만큼, stream형식으로 한 줄 단위로 입력받는 함수.