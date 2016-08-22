# 概要
exitシステムコールは，プロセスを終了するためのシステムコールです．

## exit
exitシステムコールは引数を一つとり，引数の値がシステムに返されます(r0に代入)．プロセスが終了するのでいわゆる返り値はありません．

exitのインタフェースは以下の通りです．

```c:usr/src/libc/sys/exit.s
# C library -- exit

# exit(code)
# code is return in r0 to system

        .set    exit,1
.globl  _exit
.globl  __cleanup

        .align  1
_exit:
        .word   0x0000
        calls   $0,__cleanup
        chmk    $exit
        halt
```

最後にhalt命令を実行していることから，値が返らないということが分かります．

以下がexitシステムコールの実体です．

```c:usr/src/sys/sys/sys1.c
/*
 * exit system call:
 * pass back caller's arg
 */
rexit()
{
	register struct a {
		int	rval;
	} *uap;

	uap = (struct a *)u.u_ap;
	exit((uap->rval & 0377) << 8);
}

/*
 * Release resources.
 * Save u. area for parent to look at.
 * Enter zombie state.
 * Wake up parent and init processes,
 * and dispose of children.
 */
exit(rv)
{
	register int i;
	register struct proc *p, *q;
	register struct file *f;
	extern int Umap[];
	int ftable[UPAGES + MAXUMEM/128];
	
	(略)

	xfree();
	acct();

	/* free data, stack, u-area, and page-tables */
	memfree((int *)&u + UPAGES*128 + u.u_tsize, u.u_dsize);
	memfree(((int *)&u) + USIZE*128 - u.u_ssize, u.u_ssize);
	for(i=USIZE; --i>=0; )
		ftable[i] = Umap[i];
	memfree(ftable, USIZE);

	p->p_stat = SZOMB;
	((struct xproc *)p)->xp_xstat = rv;
	((struct xproc *)p)->xp_utime = u.u_cutime + u.u_utime;
	((struct xproc *)p)->xp_stime = u.u_cstime + u.u_stime;
	for(q = &proc[0]; q < &proc[NPROC]; q++)
		if(q->p_ppid == p->p_pid) {
			wakeup((caddr_t)&proc[1]);
			q->p_ppid = 1;
			if (q->p_stat==SSTOP)
				setrun(q);
		}
	for(q = &proc[0]; q < &proc[NPROC]; q++)
		if(p->p_ppid == q->p_pid) {
			wakeup((caddr_t)q);
			swtch();
			/* no return */
		}
	swtch();
}
```

利用していたリソースを開放して，最後に``swtch()``を呼び出してプロセスを切り替えています．

## 実装例(Java)
以下に実装例を示します．基本的にプロセスの実行を終了するだけなので，JavaAPIをそのまま使います．
ただし，forkされた子プロセスの場合はexitせずに親プロセスに終了を伝える必要があります．

```java:exit
case 1: { // exit
	int argnum = memory.readInt(reg[Cpu.ap]);
	int exnum = memory.readInt(reg[Cpu.ap] + 4);
	System.exit(exnum);			
	break;
}
```
