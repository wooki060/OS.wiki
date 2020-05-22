# ***HW#3 LWP 구현***
## ***proc***
>
#### ***proc.c*** : 전체적인 코드변화를 준 부분, 아래에서 함수별로 설명함
~~~c
...
int nextpid = 1;
int nexttid = 1;     //tid값을 할당하기 위한 변수
extern void forkret(void);
extern void trapret(void);
static void wakeup1(void *chan);
void thread_clean(struct proc*);     //스레드들을 초기화 시켜주기 위한 함수, 여러군데에서 사용되어 함수로 사용.
...
~~~
#### ***proc.h*** : 프로세스에서 쓸 변수 들을 정의하는 헤더파일
~~~c
...
struct kvm_heap{
  uint data[NPROC];    //공간을 가리키는 배열
  int size;     //메모리 크기
};
struct proc {
  ...
  //추가된 부분
  int tid;     //스레드 id
  struct proc *master;     //master구조체, 스레드 생성시 마스터 스레드를 가르키는 proc구조체, master스레드는 사실상 프로세스와 다를 것 없다.
  void *retval;     //thread_exit 에서 retval 반환을 위한 변수
  uint add_b;    //heap에 주소공간을 할당하기 위해 사용하는 변수, 스레드만 사용
  struct kvm_heap kvm_heap;     //heap공간의 빈공간을 나타내는 구조체, 마스터만 사용
};
...
~~~
#### ***allocproc*** : 프로세스를 생성하며 사용하기 위한 값들을 초기화 해두는 함수
~~~c
  ...
  p->tid=0;     //tid를 0으로 초기화
  p->master=0;    //master는 0으로 초기화, 존재할 경우 지정
  release(&ptable.lock);
  // Allocate kernel stack.
  if((p->kstack = kalloc()) == 0){
    p->state = UNUSED;
    return 0;
  }
 ...
  memset(&p->kvm_heap, 0, sizeof p->kvm_heap);     //kvm_heap배열 초기화
  return p
~~~
#### ***growproc*** : heap에 대한 정보는 master만 가지고 있으므로 반환값이 기존의 0이 아닌 이전 sz 값을 반환함
~~~c
int
growproc(int n)
{
  uint sz, oldsz;     //oldsz 기존의 sz를 반환해주기 위해 저장하는 변수
  struct proc *curproc = myproc();
  struct proc *p;
  acquire(&ptable.lock);
  p = (curproc->master) ? curproc->master : curproc;     //master가 존재할 경우 master로 프로세스를 올려줌.
  sz = p->sz;
  oldsz = sz;     //기존의 sz를 저장
  if(n > 0){
    if((sz = allocuvm(curproc->pgdir, sz, sz + n)) == 0)
      goto bad;     //release후 종료
  } else if(n < 0){
    if((sz = deallocuvm(curproc->pgdir, sz, sz + n)) == 0)
      goto bad;     //release후 종료
  }
  p->sz = sz;
  release(&ptable.lock);
  switchuvm(curproc);
  return oldsz;     //이전 sz반환
bad:
  release(&ptable.lock);
  return -1;
}
~~~
#### ***fork*** : 스레드 또한 프로세스 처럼 인식하여 동작함
스레드들은 master의 sz에 의존하므로 스레드일 경우 master의 sz를 사용하도록 나누어 처리
~~~c
 ...
  if(curproc->tid > 0)     //스레드일 경우
    np->pgdir = copyuvm(curproc->pgdir, curproc->master->sz);
  else     //프로세스이거나 master스레드의 경우
    np->pgdir = copyuvm(curproc->pgdir, curproc->sz);
  // Copy process state from proc.
  if(np->pgdir == 0){
    kfree(np->kstack);
    np->kstack = 0;
    np->state = UNUSED;
    return -1;
  }
...
return pid;
~~~
#### ***exit*** : 프로세스를 종료시키는 함수
스레드에서 이 함수가 호출된 경우 관련된 모든 스레드들도 종료 되어야하기 때문에, 자신을 종료 후 master스레드를 깨우고, master스레드는 다른 스레드들이 종료될 때 까지 확인하며 기다린 후 종료된다.
~~~c
 ...
  if(curproc->master){     //master스레드가 존재하는 경우(master스레드가 아닌 경우)
 ...
    curproc->master->killed = 1;     //현재 스레드의 master의 killed 를 1로 바꿈(master스레드 종료)
    wakeup1(curproc->master);     //master스레드를 깨움(깨워서 종료시킴)
  }
  else{
    acquire(&ptable.lock);
    int s_cnt;   //스레드의 갯수를 세기윟나 변수
    for(;;){     //종료조건까지 무한루프
      s_cnt=0;     //초기화
      for(p=ptable.proc; p<&ptable.proc[NPROC];p++){
        if(p->master == curproc){     //master밑의 스레드들을 찾음
          if(p->state == ZOMBIE)     //이미 종료되어 좀비인 경우
            thread_clean(p);     //스레드 값 초기화
          else{
            s_cnt++;     //스레드 갯수 증가
            p->killed=1;     //killed를 1로주고
            wakeup1(p);     //깨워서 종료
          }
        }
      }
      if(s_cnt == 0)     //모든 스레드가 종료된 경우 루프를 벗어남
        break;
      sleep(curproc, &ptable.lock);
    }
 ...
    wakeup1(curproc->parent);     //부모 프로세스를 깨움(실행)
  }
 ...
~~~
#### ***kill*** : 현재 프로세스가 CPU를 독점하여 사용하게 해주는 함수
인자로 비밀번호를 받아서 일치할 경우 CPU를 독점하여 사용하게 해줌, 독점중에 다시 호출되면 프로세스는 priority는 0으로 L0큐로 가고, CPU독점이 해제되어 MLFQ스케쥴러로 돌아감. 비밀번호가 틀리면 프로세스 강제종료.
~~~c
  struct proc *p;
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid && p->tid == 0){     //master스레드의 경우만 kill시킴
      p->killed = 1;
 ...
}
~~~
#### ***thread_create*** : 스레드를 생성하는 함수
fork와 유사하게 구현되었으며, 스레드 구현을 위해 master구조체, tid 값이 추가되었고, 메모리를 공유하고, 스레드용 heap영역을 가짐.
~~~c
  int i;
  uint sz, sp, add_b;
  pde_t *pgdir;
  struct proc *np;
  struct proc *curproc = myproc();
  struct proc *master = curproc->master ? curproc->master : curproc;     //master스레드를 찾음
  if((np = allocproc()) == 0){
      return -1;
  }
  --nextpid;
  np->master = master;
  np->pid = master->pid;
  np->tid = nexttid++;
  acquire(&ptable.lock);
  pgdir = master->pgdir;
  if(master->kvm_heap.size){
    add_b = master->kvm_heap.data[--master->kvm_heap.size];
  }else{
    add_b = master->sz;
    master->sz += 2*PGSIZE;
  }
  if((sz = allocuvm(pgdir, add_b, add_b + 2*PGSIZE)) == 0){
    np->state = UNUSED;  
    return -1;
  }
  release(&ptable.lock);
  *np->tf = *master->tf;
  for(i = 0; i < NOFILE; i++)
    if(master->ofile[i])
      np->ofile[i] = filedup(master->ofile[i]);
  np->cwd = idup(master->cwd);
  safestrcpy(np->name, master->name, sizeof(master->name));
  sp = sz - 4;
  *((uint*)sp) = (uint)arg;
  sp -= 4;
  *((uint*)sp) = 0xffffffff;
  np->pgdir = pgdir;
  np->add_b = add_b;
  np->sz = sz;
  np->tf->eip = (uint)start_routine;
  np->tf->esp = sp;
  *thread = np->tid;
  acquire(&ptable.lock);
  np->state = RUNNABLE; 
  release(&ptable.lock);
  return 0;
}
~~~
#### ***thread_exit*** : 스레드를 종료시키는 함수
exit처럼 동작하고 마직막에 parent가 아닌 master스레드를 깨움
~~~c
  struct proc *curproc = myproc();
  int fd;
  for(fd = 0; fd < NOFILE; fd++){
    if(curproc->ofile[fd]){
      fileclose(curproc->ofile[fd]);
      curproc->ofile[fd] = 0;
    }
  }
  begin_op();
  iput(curproc->cwd);
  end_op();
  curproc->cwd = 0;
  acquire(&ptable.lock);
  curproc->retval = retval;
  wakeup1(curproc->master);
  curproc->state = ZOMBIE;
  sched();
  panic("zombie exit");
}
~~~
#### ***thread_join*** : 스레드가 가다리게 하는 함수
wait함수와 유사하게 구현되었고, 자식스레드가 아닌 master이외의 스레드들을 기다리게 함.스레드에서 사용한 값들을 초기화 하기위해서 thread_clean이 사용되었는데 스레드가 종료될때 마다 초기화가 되어야 하므로, 다른 함수에서도 많이 사용해서 따로 함수를 만들어 구현했다.
~~~c
  struct proc *p;
  struct proc *curproc = myproc();
  if(curproc->master != 0){
    return -1;
  }
  acquire(&ptable.lock);
  for(;;){
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->tid != thread)
        continue;
      if(p->master != curproc){
        release(&ptable.lock);
        return -1;
      }
      if(p->state == ZOMBIE){
        *retval = p->retval;
        thread_clean(p);
        release(&ptable.lock);
        return 0;
      }
    }
    if(curproc->killed){
      release(&ptable.lock);
      return -1;
    }
    sleep(curproc, &ptable.lock);
  }
~~~
#### ***thread_clean*** : 스레드 값들을 초기화시키는 함수
~~~c
 kfree(p->kstack);
  p->kstack = 0;
  p->master->kvm_heap.data[p->master->kvm_heap.size++] = p->add_b;
  p->pid = 0;
  p->parent = 0;
  p->master = 0;
  p->name[0] = 0;
  p->killed = 0;
  p->state = UNUSED;
  deallocuvm(p->pgdir, p->sz, p->add_b);
~~~
#### ***kill_threads*** : 스레드들을 종료시키는 함수(exec함수 호출 시 사용 됨)
첫번째 실행시 killed 를 1로하고 sleep시킴, 그 후 다시 시행되면 스레드들을 깨워서 종료시킴.모든 스레드 들이 종료되는 것을 기다려주기 위해서 master스레드를 부모프로세스로 만들고 그 후 모두 종료될 때 까지 wait으로 기다림.
~~~c
  int pid = curproc->pid;
  struct proc* p;
  acquire(&ptable.lock);
  if(myproc()->killed){
    release(&ptable.lock);
    return;
  }
  for(p=ptable.proc;p<&ptable.proc[NPROC];p++){
    if(p->pid != pid || p==curproc)     //현재 스레드가 아니면서 같은pid값을 가지는 스레드일 경우만 실행
      continue;
    if(check == 0){     //첫번째 실행 시
      p->killed = 1; 
      p->chan = 0;
      p->state = SLEEPING;     //exec이 완료될때 까지 재움
    }
    else{     //두번째 실행 시
      p->parent = curproc;     //부모프로세스를 현재 프로세스로 바꿈.
      p->state = RUNNABLE;     //실행시킴
    }
  }
  release(&ptable.lock);
  if(check == 1)
    wait();     //모두 끝날 때 까지 기다림
~~~
## ***SYSTEM CALL***
 system call 함수를 사용하기 위해 처리해 줘야하는 부분
>
#### ***sysproc.c***
proc.c에서 사용한 getlev,setpriority,monopolize 함수를 systemcall 함수로 사용할 수 있게 함
~~~c
...
int
sys_sbrk(void)
{
  int addr;
  int n;
  if(argint(0, &n) < 0)
    return -1;
  if((addr = growproc(n)) < 0)     //주소값에 이전 sz값을 growproc함수를 이용하여 가져와서 넣어줌
    return -1;
  return addr;
}
...
int sys_thread_create(void)     //스레드생성
{
  int thread, routine, arg;
  if(argint(0, &thread) < 0)
    return -1;
  if(argint(1, &routine) < 0)
    return -1;
  if(argint(2, &arg) < 0)
    return -1;
  return thread_create((thread_t*)thread, (void*)routine, (void*)arg);
}
int sys_thread_exit(void)     //스레드 종료
{
  int retval;
  if(argint(0, &retval) < 0)
    return -1;
  thread_exit((void*)retval);
  return 0;
}
int sys_thread_join(void)     //스레드 조인
{
  int thread, retval;
  if(argint(0, &thread)<0)
    return -1;
  if(argint(1, &retval)<0)
    return -1;
  return thread_join((thread_t)thread, (void**)retval);
}
~~~
시스템 콜 함수를 선언하기 위해 추가해줘야 되는 파일들.
#### ***defs.h***
~~~c
...
struct proc*    myproc();
int             thread_create(thread_t* thread, void* (*start_routine)(void*), void* arg);
void            thread_exit(void* retval);
int             thread_join(thread_t thread, void** retval);
void            kill_threads(struct proc*,int);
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
SYSCALL(thread_create)
SYSCALL(thread_exit)
SYSCALL(thread_join)
~~~
#### ***user.h***
~~~c
struct stat;
struct rtcdate;
...
int thread_create(thread_t*, void*, void*);
void thread_exit(void*) __attribute__((noreturn));
int thread_join(thread_t, void**);
...
~~~
#### ***syscall.c***
~~~c
...
extern int sys_thread_create(void);
extern int sys_thread_exit(void);
extern int sys_thread_join(void);
...
static int (*syscalls[])(void) = {
...
[SYS_thread_create] sys_thread_create,
[SYS_thread_exit]   sys_thread_exit,
[SYS_thread_join]   sys_thread_join,
};
...
~~~
#### ***syscall.h***
~~~c
...
#define SYS_thread_create 28
#define SYS_thread_exit 29
#define SYS_thread_join 30
~~~

## ***실행결과***
>
<img src="/uploads/bfd8129028209928a00252738cfcadf3/스크린샷_2019-06-02_오전_12.16.00.png" width="200" height="500" align="left">
<img src="/uploads/8e991e17f3d966996e29ac4bc5f647c0/스크린샷_2019-06-02_오전_12.15.53.png" width="250" height="250" align="left">
<img src="/uploads/e466643b936d79f09e894b200a27d402/스크린샷_2019-06-02_오전_12.16.00.png" width="200" height"10" align="left">
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

## ***트러블 슈팅***
~~~
1. 메모리 구현 부분에서 어려움을 느꼇고, 구글링을 통해 메모리의 빈 부분을 가르키는 구조체를 추가하여 해결함.
2. exec.c를 고치는 과정에서 xv6자체가 동작을 안하거나, 실행 명령이 되지 않는 등 다양한 문제가 생겼다. 처음에는 현재 스레드를 제외한 모든 스레드를 죽이려고 하였으나, 메모리 사용 부분에서 문제가 생겼고, master스레드일 경우와 아닐 경우를 나누어서 처리해줌으로써 해결 되었다.
~~~