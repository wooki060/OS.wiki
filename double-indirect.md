# ***HW#4 double indirect 구현***
## ***fs.c***
>
bmap함수와 itrunc함수를 기본으로 주어진 single indirect 코드를 보고 추가해서 구현하였다.
#### ***bmap함수***  : double indirect할당할 때 node하나에 single indircet가 하나 붙어있다고 볼 수 있다.
~~~c
 ...
  if(bn < DINDIRECT){  //NINDIRECT보다 작은경우는 위 if문에서 할당되고 그 뒷부분 필요하면 할당해줌
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn / NINDIRECT]) == 0){  //single indirect 갯수 만큼 나눠줌 -> 그래야 indirect에 할당될 위치를 찾을 수 있음.
      a[bn / NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn % NINDIRECT]) == 0){ //할당될 위치
      a[bn % NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }
  panic("bmap: out of range");
}
~~~
#### ***itrunc함수*** : single indirect의 마지막 노드에서 indirect node가 연결되 있으므로 마지막 노드를 찾고, 거기서 위치를 찾음
~~~c
static void
itrunc(struct inode *ip)
{
  //마지막 노드를 찾은 후 한번 더 탐색하기 위해서 k,bp2,a2를 추가로 사용함
  int i,j,k;
  struct buf *bp,*bp2;
  uint *a,*a2;
  ...
  if(ip->addrs[NDIRECT+1]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
    a = (uint*)bp->data;
    for(j=0;j<NINDIRECT;j++){
      if(a[j]){  //마지막 노드를 찾음
        bp2 = bread(ip->dev,a[j]);  //bp와 a를 설정해주고 다시 탐색
        a2 = (uint*)bp2->data;
        for(k=0;k<NINDIRECT;k++){
          if(a2[k])
            bfree(ip->dev,a2[k]);  //찾음
        }
        brelse(bp2);
        bfree(ip->dev,a[j]);
        a[j] = 0;
      }
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+1]);
    ip->addrs[NDIRECT+1] = 0;
  }
...
~~~

## 추가적인 부분
>
변수추가, 상수값들 변경.
#### ***fs.h*** 
~~~c
...
#define DINDIRECT (NINDIRECT * NINDIRECT)  //double indirect를 위해 추가로 만듬, single*single과 갯수가 같음
#define MAXFILE (NDIRECT + NINDIRECT + DINDIRECT) //총 갯수
...
~~~
#### ***param.h*** 
~~~c
...
#define FSSIZE       20000  // size of file system in blocks 파일 사이즈를 1000에서 20000만으로 늘림
~~~
#### ***file.h*** 
~~~c
...
struct inode {
  ...
  uint addrs[NDIRECT+2];  //NDIRECT+1을 2로 바꿔줌
};
...
~~~


## ***실행결과***
>
![스크린샷_2019-06-20_오후_3.12.02](/uploads/96f21256421e7a58e2cca4fddc8c5f5b/스크린샷_2019-06-20_오후_3.12.02.png)