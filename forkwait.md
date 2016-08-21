
# 概要
forkシステムコールは，あるプロセス(親プロセス)からその子どもとなるプロセス(子プロセス)を生成するために使用されます．そして，waitシステムコールは親プロセスが子プロセスの実行を待つために使用されます．

## forkとwaitシステムコール
forkは子プロセスを生成し，waitは親プロセス中で実行され子プロセスの終了を待ちます．以下にforkとwaitを用いた簡単なプログラムを示します．

```c:fork/wait

int main(void) {
    int pid, wait_pid, status;
    pid = fork();
    if (pid == 0) {
        printf("child process\n");
        exit(0);
    }
    printf("wait parent\n");
    wait_pid = wait(&status);
    if (wait_pid == pid) {
        printf("parent continue\n");
    }
    return 0;
}

```
このプログラムは，
1. forkシステムコールで親プロセスが子プロセスを生成
2. 子プロセスでは"child process"を出力し終了．
3. 親プロセスは"wait parent"と出力した後，waitシステムコールで子プロセスの終了を待機
4. 子プロセスが終了すると親プロセスに制御が戻り"parent continue"を出力
5. 最後に親プロセスが終了

という動作をします．以下詳細に説明します．

forkシステムコールが呼び出されると，OSは親プロセスのメモリや状態(PSW)を複製し子プロセスを生成します．その後，システムコールから戻って通常の実行となりますが，子プロセスで実行する処理と親プロセスで実行する処理を分離し(普通はそうです)，上記の例のように親が子を待つ状況では親の処理をこの処理を識別できなければいけません．そのため，forkシステムコールから戻るとき，OSは子プロセスに対しては0を返し，親プロセスに対しては子プロセスのプロセス番号(!=0)を返します．
そのため，プログラマは返り値が0か否かによって子プロセスかどうかを判断することができます．
上記の例では，``pid = fork()``でプロセスを生成し，次の``if (pid == 0)``の分岐で子プロセスの処理かどうかを判定して``if``ブロックで子プロセスの処理を記述しています．この``if``ブロック内部では最後に``exit(0)``を呼び出してプロセスを終了させていますが，これは子プロセスの終了であって親プロセスの終了ではないことに注意して下さい．一方，親プロセスに制御が戻ると，``pid``は0以外の値が返されていることになり，``if``ブロックには入りません．そこで親プロセスの処理ではwaitシステムコールを発行します．ここで親プロセスは実行を中断し，処理が子プロセスに移ります．waitシステムコールは処理に成功すると子プロセスのプロセスIDを返し，失敗すると-1を返します．また，引数で子プロセスの終了状態を格納するアドレスを受け取ります．子プロセスが``exit(0)``で終了するとこの0がwaitの引数で渡されたアドレスに書き込まれることになります．そして，子プロセスが終了すると``wait_pid``に値が代入され，親プロセスに制御が移ります．

以下にこの制御の流れのシーケンス図を示します．


![fork/wait](https://box.c.yimg.jp/res/box-s-g67ybukdak36jutkeqvlhpimf4-1001?uid=7a2e3893-ce1a-4e43-b0e9-e6b3c11c8536&etag=644d3b8f147174650426775)

fork，waitシステムコールのインタフェースは以下の通りです．

```c:usr/src/libc/sys/fork.s
# pid = fork();
#
# r1 == 0 in parent process, r1 == 1 in child process.
# r0 == pid of child in parent, r0 == pid of parent in child.

        .set    fork,2
.globl  _fork

_fork:
        .word   0x0000
        chmk    $fork
        tstl    r1              # child process ?
        bneq    child   # yes
        bcc     parent          # if c-bit not set, fork ok
        jmp     cerror
child:
        clrl    r0
parent:
        ret

```
ここにあるように，forkではr1==0の場合親プロセスであることを示し，親の場合は``bcc parent``でジャンプして``ret``するようです．一方，``r1==1``の場合は``bneq child``でジャンプし，``clar r0``でr0をクリアしています．よって，子プロセスの場合は0が返されることになり，上記の説明と合致します．


```c:usr/src/libc/sys/wait.s
# pid = wait(0);
#   or,
# pid = wait(&status);
#
# pid == -1 if error
# status indicates fate of process, if given

        .set    wait,7
.globl  _wait
.globl  cerror

        .align  1
_wait:
        .word   0x0000
        chmk    $wait
        bcc     noerror
        jmp     cerror
noerror:
        tstl    4(ap)           # status desired?
        beql    nostatus        # no
        movl    r1,*4(ap)       # store child's status
nostatus:
        ret
```
waitでは，``wait(0)``で実行されたか，``wait(&status)``で実行されたかを``tstl 4(ap)``で確認し，後者で実行された場合は``movl r1, *4(ap)``でstatusに書き込んでいます．これもまた上記の説明と合致しています．

## forkの実体
以下にforkシステムコールの実体を示します．

```c:usr/src/sys/sys/sys1.c
fork()
{
	register struct proc *p1, *p2;
	register a;
    (...略)
	a = 0;
	p2 = NULL;
	for(p1 = &proc[0]; p1 < &proc[NPROC]; p1++) {
		if (p1->p_stat==NULL && p2==NULL)
			p2 = p1;
		else {
			if (p1->p_uid==u.u_uid && p1->p_stat!=NULL)
				a++;
		}
	}
	(...略)
	p1 = u.u_procp;
	if(newproc()) {
		u.u_r.r_val1 = p1->p_pid;
		u.u_r.r_val2 = 1;  /* child */
		u.u_start = time;
		u.u_cstime = 0;
		u.u_stime = 0;
		u.u_cutime = 0;
		u.u_utime = 0;
		u.u_acflag = AFORK;
		return;
	}
	u.u_r.r_val1 = p2->p_pid;

out:
	u.u_r.r_val2 = 0;
}
```
これを見ると，対象となるプロセスを探し，その後``newproc()``でプロセスを作成しているようです．そして，``if``ブロックでは新しいpidの設定とchildか否かを判断する``u.u_r.r_val2 = 1``が行われています．この結果，先ほど説明した``r1 == 1``の場合は子プロセスであるという判断ができるようです．

## fork実装例(Java)

```java:fork
case 2: { // fork
	int argnum = memory.readInt(reg[Cpu.ap]);
			
	// for child process
	reg[Cpu.r0] = ctx.getPid();
	reg[Cpu.r1] = 1;					
	cpu.clearCarry();
			

	childCtx = ctx.clone();
	int cpid = childCtx.getPid();
				
	// for parent process
	reg[Cpu.r0] = cpid;
	reg[Cpu.r1] = 0;
	break;
}
```
forkでは，親プロセスのr0に現在のpid, r1に1を代入した状態でメモリや　PSW，レジスタを内包したctxをcloneし，保持します．このcloneはディープコピーしなければいけません．コピーしたchildCtxはまだ実行せず保持し，waitが呼び出されるまで実行させません．そして，親プロセスに制御を戻すため，r0に子プロセスのpidを代入し，r1を0にして戻します．こうすることで，forkシステムコールの仕様に合わせています．

```java:wait
case 7: { // wait
	int argnum = memory.readInt(reg[Cpu.ap]);
	int saddr = memory.readInt(reg[Cpu.ap] + 4); // status address

	if (childCtx != null) {
		int cpid = childCtx.getPid();
		childCtx.start();
		if (saddr != 0) {
			memory.writeInt(saddr, 0); // write status
		}
		reg[Cpu.r0] = cpid;		
	}
			
	cpu.clearCarry();	
	break;
	}
```
waitでは，childCtxの存在を確認し，forkによって作成してあればそのchildCtxを実行します(childCtx.start())．この実行が終わるのは子プロセスで``exit``システムコールが実行された時です．子プロセスの実行が終わったので，親プロセスのr0に子プロセスのpidを代入して戻ります．

## 動作確認
冒頭で示したプログラムを実行し，

```
wait parent
child process
parent continue
```

このように表示されたら正確に実装できていると確認できます．