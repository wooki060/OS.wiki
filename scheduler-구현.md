# ***HW#2 sheduler 구현***
## ***proc***
>
#### ***proc.h*** : 프로세스에서 쓸 변수 들을 정의하는 헤더파일
~~~c
...
struct proc {
  ...
  //추가된 부분
  int tick;     //각 프로세스 마다 tick을 세주기 위한 변수
  //mlfq에서 사용
  int prior_num;     //priority를 결정해주는 변수(값이 클수록 priority가 높음.)
  int lev;     //lev를 결정하는 변수(L0,L1큐 어디에 있는지 확인)
  int mono;     //monopolize함수가 실행 됬는지 확인하는 변수
};
...
~~~
#### ***allocproc*** : 프로세스를 생성하며 사용하기 위한 값들을 초기화 해두는 함수
~~~c
  ...
  struct proc *p;
  char *sp;
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++)
    if(p->state == UNUSED)
      goto found;
  release(&ptable.lock);
  return 0;
found:
  p->state = EMBRYO;
  p->pid = nextpid++;
  p->lev = 0;     //초기화, L0,L1큐를 구분하기위한 변수
  p->prior_num = 0;     //초기화, prioirty를 주는 변수
  p->tick =0;     //초기화, 각 프로세스의 tick을 세는 변수
  p->mono=0;     //초기화, monopoly함수를 사용했을 때 확인하는 변수
  release(&ptable.lock);
  // Allocate kernel stack.
  if((p->kstack = kalloc()) == 0){
    p->state = UNUSED;
    return 0;
  }
 ...
~~~
#### ***scheduler*** : #ifdef,#elif,#else를 사용하여 기존의 RR과 FCFS,MLFQ를 FLAG에 따라 각각 구현해줌
fcfs는 기장 먼저 생성된 프로세스 부터 먼저 실행하고 먼저 생선된 프로세스 일수록 pid값이 작기 때문에,  모든 프로세스를 돌며 가장 pid값이 작은 프로세스를 찾아 switch하는 방식으로 실행시킨다
~~~c
#ifdef FCFS_SCHED     //FCFS
    struct proc *minP=0;     //가작 먼저 생성된 프로세스를 찾기 위한 proc변수
    for(p = ptable.proc; p<&ptable.proc[NPROC];p++){     //ptable에 존재하는 모든 프로세스를 확인
      if(p->state != RUNNABLE)     //p프로세스 상태가 runnable이 아닐 경우 다음 프로세스로 넘어감
        continue;
      if(minP != 0){     //minP에 값이 존재할 경우
        if(p->pid < minP->pid)     //pid값을 비교하여 최소값인 프로세스를 찾음
          minP=p;
      }   
      else     //minP가 초기화된 상태일 경우 p는 현재 확인한 프로세스 중 가장 먼저 생성된 프로세스
        minP = p;
    }
    if(minP != 0){     //현재 동작중인 프로세스보다 먼저 생성된 프로세스를 찾았을 때 context switch
      minP->tick=0;     //switch하여 시작 될 프로세스의 tick을 초기화 시켜줌(CPU를 얻은 시점부터 몇 tick동안 진행중인지 세기 위해서)
      c->proc = minP;
      switchuvm(minP);
      minP->state = RUNNING;
      swtch(&(c->scheduler), minP->context);
      switchkvm();
      c->proc = 0;
    }
~~~
mlfq에서 L0큐는 RR방식으로 L0큐에 프로세스가 없을 시 L1큐에 대해서 priority를 기준으로 먼저 실행시킨다.
ptable을 하나더 구현하지 않아도 프로세스마다 lev라는 변수를 주어 L0큐에 있는지 L1큐에 있는지 확인 가능하여 ptable은 하나로 구현
~~~c
#elif MLFQ_SCHED     //MLFQ
    int lv0_num=0;     //L0큐의 프로세스 갯수를 세기 위한 변수
    for(p=ptable.proc; p < &ptable.proc[NPROC];p++){     //기존의 RR방식으로 구현
      if(p->state != RUNNABLE || p->lev != 0)     //lv0, L0큐에 대해서만 확인함
        continue;
      lv0_num++;     //L0큐에 프로세스가 몇개 존재하는지 셈
      p->tick=0;     //tick을 초기화 하고 context switch
      c->proc=p;
      switchuvm(p);
      p->state = RUNNING;
      swtch(&(c->scheduler), p->context);
      switchkvm();
      c->proc=0;
    }
    if(lv0_num==0){     //L0큐가 비었을 때 L1큐 스케줄링
      struct proc *priorP=0;     //가장 priority가 높은 프로세스를 찾아주기 위한 변수
      for(p=ptable.proc; p<&ptable.proc[NPROC];p++){     //모든 프로세스 확인
        if(p->state != RUNNABLE)     //runnable인 상태에 대해서만 확인
          continue;
        if(priorP != 0){     //priorP에 값이 존재할 경우
          if(priorP->prior_num < p->prior_num)       //prior_num으로 비교, 값이 클 수록 우선순위
            priorP=p;
          else if(priorP->prior_num == p->prior_num && priorP->pid > p->pid){     //prior_num값이 같을 경우 먼저 생성된 프로세스가 우선순위가 높음(pid값이 작을수록 우선순위)
            priorP=p;
          }
        }
        else     //priorP에 값이 없을 경우 현재까지 p가 가장 우선순위
          priorP=p;
      }
      if(priorP != 0){     //현재 보다 더 우선순위가 높은 프로세스를 찾았을 때
        priorP->tick=0;     //tick초기화 시키고 switch
        c->proc =priorP;
        switchuvm(priorP);
        priorP->state = RUNNING;
        swtch(&(c->scheduler),priorP->context);
        switchkvm();
        c->proc = 0;
      }
    }
~~~
#### ***getlev*** : 프로세스의 level을 반환하는 함수(L0큐인지 L1큐인지)
~~~c
int getlev(void){
    return myproc()->lev;
}
~~~
#### ***setpriority*** : priority를 설정하는 함수
인자로 받은 pid값과 pid가 같은프로세스를 ptable에서 찾은 후, prior_num을 설정해줌
~~~c
void setpriority(int pid, int prior){
  struct proc *p;
  acquire(&ptable.lock);     //다른 곳에서 사용하지 못하게 잠금
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){     //모든 프로세스 확인
    if(p->pid == pid){     //pid값이 같은 프로세스를 찾으면
      if(prior <= 10)     //priority값이 10보다 작을 경우 설정
        p->prior_num = prior;
      else{    //아닐 시 유저의 잘못이므로 출력후 프로세스 종료
        cprintf("prior is 0 to 10  killed process : %d\n",pid);
        p->killed = 1;
      }
      break;     //종료
    }
  }
  release(&ptable.lock);     //잠금 해제
}
~~~
#### ***monopolize*** : 현재 프로세스가 CPU를 독점하여 사용하게 해주는 함수
인자로 비밀번호를 받아서 일치할 경우 CPU를 독점하여 사용하게 해줌, 독점중에 다시 호출되면 프로세스는 priority는 0으로 L0큐로 가고, CPU독점이 해제되어 MLFQ스케쥴러로 돌아감. 비밀번호가 틀리면 프로세스 강제종료.
~~~c
void monopolize(int pass){
  if(pass == 2015004448){     //비밀번호는 학번으로 검사
    if(myproc()->mono == 0){     //mono가 0일 경우
        myproc()->lev=0;     //독점중에 lev은 0이됨
        myproc()->mono=1;      //mono인자를 1로 바꿔줌. ->trap.c에서 mono가 1일시 스케줄러가 작동하지 않게 해줌
    }
    else{     //1일 경우 
        myproc()->lev=0;      //레벨 초기화
        myproc()->prior_num=0;       //priority 초기화
        myproc()->mono = 0;     //mono 0
    }
  }
  else{     //비밀번호가 틀렸을 경우
    cprintf("Invalid password, killed process : %d\n",myproc()->pid);     //비밀번호 틀렸다고 출력
    kill(myproc()->pid);     //프로세스 종료
  }
}
~~~
#### ***boost*** : 존재하는 모든프로세스 들을 boosting시키는 함수
trap에서 ptable에 접근할 수 없기 때문에 함수를 이용하여 proc에서 사용(lev, prior_num,tick 초기화)
~~~c
void boost(){
  struct proc *p;
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    p->lev=0;
    p->prior_num=0;
    p->tick=0;
  }
  release(&ptable.lock);
}
~~~
#### ***priorCheck*** : mlfq의 L1큐에서 매 tick마다 체크해주기 위한 함수
현재 프로세스보다 더 높은 우선순위를 가진 프로세스가 생길경우 체크해서 yield시킴
~~~c
void priorCheck(struct proc *rp){
  struct proc *p;
  int ch=0;     //yield시킬 프로세스가 존재하는 체크해주는 변수
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->state != RUNNABLE)
      continue;
    if(p->lev == 0){     //L0큐의 프로세스가 깨어나면 yield시켜야함
      ch=1;
      break;
    }
    if(rp->prior_num < p->prior_num){     //현재 프로세스보다 우선순위의 큐가 깨어나면 yield시켜야함
      ch=1;
      break;
    }
    else if(rp->prior_num == p->prior_num && rp->pid > p->pid){
      ch=1;
      break;
    }
  }
  release(&ptable.lock);
  if(ch == 1) yield();     //yield시켜야할 조건이 있는 경우 yield
}
~~~

### ***Makefile***
>
SCHED FLAG를 추가하여 스케줄러를 구분하여 실행 할 수 있게 해줌
~~~c
...
ifndef SCHED_POLICY     //SCEHD_POLICY FLAG를 추가해줌 make시에 FCFS,MLFQ,RR로 사용할 수 있게 해줌
SCHED_POLICY := DEFAULT     //아무것도 없을 시 DEFAULT(RR)
endif
CC = $(TOOLPREFIX)gcc
AS = $(TOOLPREFIX)gas
LD = $(TOOLPREFIX)ld
OBJCOPY = $(TOOLPREFIX)objcopy
OBJDUMP = $(TOOLPREFIX)objdump
CFLAGS = -fno-pic -static -fno-builtin -fno-strict-aliasing -O2 -Wall -MD -ggdb -m32 -Werror -Wno-unused-variable -Wno-unused-function -fno-omit-frame-pointer -D $(SCHED_POLICY)     //make 할 때 SCHED FLAG를 추가해 줌
CFLAGS += $(shell $(CC) -fno-stack-protector -E -x c /dev/null >/dev/null 2>&1 && echo -fno-stack-protector)
...
UPROGS=\     //uprogs에 test파일 추가
...
	_test_yield\
	_p2_fcfs_test\
	_p2_mlfq_test\
...
EXTRA=\
	mkfs.c ulib.c user.h cat.c echo.c forktest.c grep.c kill.c\
	ln.c ls.c mkdir.c rm.c stressfs.c usertests.c wc.c zombie.c\
	printf.c umalloc.c my_userapp.c my_getppdid.c user_app.c test_yield.c\
	README dot-bochsrc *.pl toc.* runoff runoff1 runoff.list\
	p2_fsfc_test.c p2_mlfq_test.c\     //test파일 extra에 추가
...
~~~

## ***SYSTEM CALL***
 system call 함수를 사용하기 위해 처리해 줘야하는 부분
>
#### ***sysproc.c***
proc.c에서 사용한 getlev,setpriority,monopolize 함수를 systemcall 함수로 사용할 수 있게 함
~~~c
...
int sys_getlev(void){     //getlev 함수는 int값을 반환하기 때문에 return getlev();
  return getlev();
}
int sys_setpriority(void){     //setpriority 반환값이 없어서 함수 호출 후 return 0.
  int pid, prior;     //setpriority에서 pid,prior값을 저장하기 위한 변수
  argint(0,&pid);     //pid에 첫번째 argument 저장
  argint(1,&prior);     //prior에 두번째 argument 저장
  setpriority(pid,prior);
  return 0;
}
int sys_monopolize(void){     //monopolize 반환값이 없어서 함수 호출 후 return 0.
    int pass;     //monpolize에서 pass값을 저장하기 위한 변수
    argint(0,&pass);     //pass에 첫번째 argument값 저장
    monopolize(pass);
    return 0;
}
~~~
시스템 콜 함수를 선언하기 위해 추가해줘야 되는 파일들.
#### ***defs.h***
~~~c
...
struct proc*    myproc();
int             getlev(void);
void            setpriority(int, int);
void            monopolize(int);
void            boost(void);     //모든 큐를 boosting시켜주는 함수(시스템 콜 아님)
void            priorCheck(struct proc*);     //더높은 우선순위를 가진 프로세스가 있는지 확인해줌(시스템 콜 아님)
...
~~~
#### ***usys.S***
~~~c
#include "syscall.h"
#include "traps.h"
#define SYSCALL(name) \
  .globl name; \
  name: \
    movl $SYS_ ## name, %eax; \
    int $T_SYSCALL; \
    ret
...
SYSCALL(getlev)
SYSCALL(setpriority)
SYSCALL(monopolize)
~~~
#### ***user.h***
~~~c
struct stat;
struct rtcdate;
...
int getlev(void);
int setpriority(int, int);
int monopolize(int);
...
~~~
#### ***syscall.c***
~~~c
...
extern int sys_getlev(void);
extern int sys_setpriority(void);
extern int sys_monopolize(void);
...
static int (*syscalls[])(void) = {
...
[SYS_getlev]     sys_getlev,
[SYS_setpriority]   sys_setpriority,
[SYS_monopolize]    sys_monopolize,
};
...
~~~
#### ***syscall.h***
~~~c
...
#define SYS_monopolize 25
#define SYS_getlev 26
#define SYS_setpriority 27
~~~

## ***trap.c***
>
#### ***uint boosCh*** : mlfq에서 100tick마다 boostCh시켜주는 함수를 위해 100tick을 세주는 전역변수
값은 trap.c에서 세고 proc.c에서 처리해줌
#### ***fcfs***
tick이 100에 도달 하는 동안 그 프로세스에 sleep이나 종료되지 않는다면 강제로 종료시킴.
kill함수를 사용할 수 없기 때문에 killed변수를 1로 바꿔서 같은 일을 하게 함. 각  프로세스 마다 tick을 세어야 해서 전역변수가 아닌 프로세스 마다 tick변수로 셈
~~~c
#ifdef FCFS_SCHED
    p->tick++;     //tick 1씩 증가
    if(p->tick >= 100){     //tick이 100에 도달 했을 때
      p->killed=1;     //프로세스 종료
    }
~~~
#### ***mlfq***
L0에서 tick 4일 때, L1에서 tick 8일때 yield()를 호출하여 다른 프로세스를 실행시킴, monoplize가 실행중인 경우 다른 조건을 실행시키지 않고 tick과 boostCh을 0으로 유지
~~~c
#elif MLFQ_SCHED
    if(p->mono == 0){     //mono변수가 0일 경우 monopolize가 실행중이 아니다
      p->tick++;
      boostCh++;
      if(p->lev == 1)     //현재 프로세스보가 L1큐에 있을 때 더 높은 우선순위를 가진 프로세스가 있는 경우 yield()시킴
        priorCheck(p);
      if(boostCh >= 100){     //boostCh이 100이 될 경우 tick,lev,prior_num을 0으로 초기화 하고 다른 프로세스로 바꿔준다.
        yieldCh=0;     //현재 프로세스가 L1큐에 있을 때만 yield시키기 위해 확인하는 변수
        if(p->lev == 1)     //L1에 있으면 1로바꿔줌
          yieldCh=1;
        boostCh=0;     //초기화
        boost();     //모든 프로세스들을 lev,prior_num,tick을 초기화 시키는 함수
        if(yieldCh == 1)     //현재 프로세스가 L1큐에 있을 때만 yield시킴(L0큐에 있을 때는 이미 L0큐 방식으로 스케줄링 중이기 때문에 불필요함)
          yield();     //다른 프로세스 실행 -> proc.c의 schedular에서 실행시킬 프로세스를 찾기 전에 boostCh을 초기화 하고, 모든 프로세스들을 
      }
      if(p->lev==0 && p->tick >= 4){     //L0큐이고 tick이 4가 됬을 때
        p->tick=0;     //tick초기화
        p->lev++;     //L1큐로 옮겨줌
        yield();     //다른프로세스 실행
      }
      if(p->lev==1 && p->tick >= 8){     //L1큐이고 tick이 8이 됬을 때
        if(p->prior_num > 0)     //priority가 0보다 클 경우 1감소
          p->prior_num--;
        p->tick=0;     //tick초기화
        yield();    //다른 프로세스 실행
      }
    }
    else{     //0이 아닐 경우 monopolize가 실행 중이므로 tick과 boostCh을 0으로 유지시키고 다른 작업을 하지 않는다.
      p->tick=0;
      boostCh=0;
    }
#else
~~~
#### ***프로세스 종료 시***
~~~c
  // Check if the process has been killed since we yielded
  if(myproc() && myproc()->killed && (tf->cs&3) == DPL_USER){
    cprintf("killed process : %d\n",myproc()->pid);     //프로세스가 종료 될 때 몇번 프로세스가 종료되는 지 출력 후 종료
    exit();
  }
}
~~~

## ***실행결과***
>
### ***FCFS***
<img src="/uploads/8759430805a4e19817933c4c1a024e0b/스크린샷_2019-04-25_오후_6.50.48.png" width="200" height="500" align="left">
<img src="/uploads/8759430805a4e19817933c4c1a024e0b/스크린샷_2019-04-25_오후_6.50.48.png" width="200" height="500" align="left">
<img src="/uploads/58272f0dcf2abbdb57b28795bde58985/스크린샷_2019-04-25_오후_6.51.01.png" width="200" height"10" align="left">
<img src="/uploads/751aa00395203fad49a78bcd0adeaa7b/스크린샷_2019-04-25_오후_6.51.10.png" width="200" height"100">
<br><br><br><br><br><br><br><br>
### ***MLFQ***
<img src="/uploads/1fb9d9687fd3dcf8ddf492f77294adb3/스크린샷_2019-04-25_오후_6.54.10.png" width="200" height"100">

## ***트러블 슈팅***
~~~
1. 시스템 콜 함수로 사용하기 위해서 추가해줘야 하는 파일들(defs.h, syscall.h)을 정확히 알지 못해서 오류가 계속 발생했었다. -> 이전 pdf자료들을 보고 해결
2. panic : trap -> struct proc *p를 선언하지 않은 부분에서 사용해서 오류가 뜸.(proc.c)  panic trap이라 trap.c에서 발생한 오류인 줄 알았으나 proc.c에서 오류가 낫고, 시작하는 부분이 trap.c였음. (grep -n filename*.[chS]으로 하나씩 찾아본 결과)
3. xv6실행이 되지 않음 -> kernel.asm에서 오류 코드번호를 검색하여 어느 부분이 잘못됬는지 찾음.
4. mlfq의 L1큐 실행 중 매 tick마다 priority확인을 해야하는데 trap에서 불가능 해서 proc에 새로운 함수를 만들어 처리해줌.
5. mlfq에서 전체 tick을 세서 boosting할 때 proc과 trap에서 같이 계산하여 scheduler에서 처리해 주려고 했지만 100tick에 도달하는 순간 바로 되는지 확신을 얻을 수 없어서 proc.c에 boost란 함수를 새로 만들어줌.
6. 5번에서 구현 한 것중 우선순위에 해당하는 것에 L0큐의 프로세스도 포함 시켜야 해서 추가함. 가장 우선순위가 높은 프로세스를 찾아서 비교하려고 했지만 하나라도 존재하면 탐색을 중지하고 바로 yield하게 바꿈.
~~~