# 概要
execシステムコールは，現在実行しているプロセスの実行を中断し，新しいプログラムの実行を行うシステムコールです．execシステムコールは，新しいプログラムの引数を受け取ることが出来ますが，その受け取り方の違いでexecl系かexecv系かに分かれます．しかし，VAXでは最終的にはexecveシステムコールが実行されます．

## execveシステムコール
まず，一般的なexecシステムコールについて説明します．execシステムコールは実行に失敗すると-1が返ります．一方，実行に成功した場合は返りません．返らずに新しいプログラムの実行になります．この点が他のシステムコールと異なる点です．つまり，実行中プログラムを全て上書きし，レジスタや状態などもリセットして新しいプログラムを実行します．一般的には，　forkした子プロセスに親プロセスと別の処理を実行させるような目的で使われます．

次に，execveシステムコールは，3つの引数をとります．第一引数には新しいプログラムのパス，第二引数にはそのプログラムに必要な引数が格納された配列の先頭アドレス，第三引数には環境変数が格納された配列への先頭アドレスが指定されます．つまり，他のexec系コマンドは，これらのデータを上手く作ってくれる便利な関数という扱いです．

一例としてexecvシステムコールのインタフェースをいかに示します．

```c:usr/src/libc/sys/execv.s
# execv(file, argv);
#
# where argv is a vector argv[0] ... argv[x], 0
# last vector element must be 0

.globl  _execv
.globl  _environ

_execv:
        .word   0x0000
        pushl   _environ  #  default environ
        pushl   8(ap)     #  argv
        pushl   4(ap)     #  file
        calls   $3,_execve
        ret
```

_envisionは環境変数が格納された配列の先頭アドレスを示します．つまり，execvでは3つの引数に相当するデータをスタックに積んでいることが分かります．

## execveの実体
execveシステムコールの実体を示します．

```c:usr/src/sys/sys/sys1.c
exece()
{
	register nc;
	register char *cp;
	register struct buf *bp;
	register struct execa *uap;
	int na, ne, bno, ucp, ap, c;
	struct inode *ip;

	if ((ip = namei(uchar, 0)) == NULL)

	(略)
	bp = 0;
	nc = (nc + NBPW-1) & ~(NBPW-1);
	if (getxfile(ip, nc) || u.u_error)
		goto bad;
				
	(略)
	/*
	 * copy back arglist
	 */

	ucp = USRSTACK - nc - NBPW;
	ap = ucp - na*NBPW - 3*NBPW;
	u.u_ar0[SP] = ap;
	suword((caddr_t)ap, na-ne);
	nc = 0;
	for (;;) {
		ap += NBPW;
		if (na==ne) {
			suword((caddr_t)ap, 0);
			ap += NBPW;
		}
		if (--na < 0)
			break;
		suword((caddr_t)ap, ucp);
		do {
			if ((nc&BMASK) == 0) {
				if (bp)
					brelse(bp);
				bp = bread(swapdev, swplo+bno+(nc>>BSHIFT));
				cp = bp->b_un.b_addr;
			}
			subyte((caddr_t)ucp++, (c = *cp++));
			nc++;
		} while(c&0377);
	}
	suword((caddr_t)ap, 0);
	suword((caddr_t)ucp, 0);
	setregs();
bad:
	if (bp)
		brelse(bp);
	if(bno)
		mfree(swapmap, (NCARGS+BSIZE-1)/BSIZE, bno);
	iput(ip);
}

```
第一引数のファイルを読み込んだあと，スタックに引数を積んでいることが確認できます．

## 実装例(Java)
実装例を示します．この実装では，引数で受け取ったargとenvのアドレスからargList, envListにデータを格納します．そして，第一引数のプログラムを読みこみ，読み込んだバッファとargList, envListをctxにセットします．その後，reinitメソッドの中で，
- レジスタのクリア
- スタックデータの作成(引数や環境変数)
- PSWのクリア

を行い，プログラムの実行を行います．このとき，レジスタがクリアされるため，``PC=0``となり，新しいプログラムのバッファがメモリとしてセットされているので，結果的に新しいプログラムを0番地から実行していくということになります．

```java:exece
case 0x3b: { // exece
	int argnum = memory.readInt(reg[Cpu.ap]);
	int filep = memory.readInt(reg[Cpu.ap] + 4);
	int argaddr = memory.readInt(reg[Cpu.ap] + 8);
	int envaddr = memory.readInt(reg[Cpu.ap] + 12);
	
	int pos = memory.seekZero(filep);
	String fileName = new String(memory.rawRead(filep, (pos - filep)));
	String newPath = convertPath(fileName);
	//System.out.println("fileName = " + fileName);
	//System.out.println("newName  = " + newPath);
	
	List<String> argList = new ArrayList<String>();
	String argStr = "";
	for (int i = argaddr;; i += 4) {
		int argp = memory.readInt(i);
		//System.out.printf("argp = %x\n", argp);
		if (argp == 0) break;				
		pos = memory.seekZero(argp);
		String argName = new String(memory.rawRead(argp, (pos - argp)));
		//System.out.println("argName = " + argName);
		argList.add(argName);
		argStr += argName;
		argStr += " ";
	}
	
	List<String> envList = new ArrayList<String>();
	for (int i = envaddr;; i += 4) {
		int envp = memory.readInt(i);
		//System.out.printf("envp = %x\n", envp);
		if (envp == 0) break;
		pos = memory.seekZero(envp);
		String envName = new String(memory.rawRead(envp, (pos - envp)));
		//System.out.println("envName = " + envName);
		envList.add(envName);
	}
	
	BufferedInputStream bin = new BufferedInputStream(new FileInputStream(newPath));
	ByteArrayOutputStream bout = new ByteArrayOutputStream();
	
	int count;
	byte[] buffer = new byte[1024];
	while ((count = bin.read(buffer, 0, buffer.length)) != -1) {
		bout.write(buffer, 0, count);
	}		
	byte[] rawdata = bout.toByteArray();
	bout.close();
	bin.close();
	
	ctx.setRawData(rawdata);
	ctx.setArgList(argList);
	ctx.setEnvList(envList);
	ctx.reinit();
```

## 動作確認
以下のプログラムを実行してみます．今回は，forkしてexecします．そのため，2つのプログラムを作成し，1つを子プロセスでexecします．

```c:hello.c
#include <stdio.h>

int main(argc, argv)
    char *argv[];
{       
    printf("hello %s\n", argv[1]);
}
```

このプログラムを32/V用にコンパイルし，helloという名前で保存します．

```c:fork2.c
#include <stdio.h>

int main(argc, argv)
	 char *argv[];
{
    int pid, wait_pid, status;
    pid = fork();	
    if (pid == 0) {
        printf("child process\n");
		execv("./hello", argv);
		printf("child end\n");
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

このプログラムをVAX用にコンパイルし，fork2という名前で保存します．
このプログラムでは，子プロセスの中で``execv``を呼び出し，helloを子プロセスで実行します．そのため，その直後に書かれている``printf("child end\n")``は出力されないはずです．

以下のように実行して結果が同じくなればOKです．

```
$vaxrun ./fork2 world
wait parent
child process
hello world
parent continue

```



