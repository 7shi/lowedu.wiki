stat

#概要
statシステムコールは，ファイルの属性を調べるためのシステムコールです．
ファイルサイズやファイルの所有者などの情報を調べることができます．

##stat
statシステムコールは，第一引数にファイルのパス，第二引数に``struct stat``型のポインタを取ります．
ファイルの属性は，この``struct stat``型の構造体に書き込まれます．また，実行に成功した場合0，失敗した場合は-1が返ります．

statシステムコールのインタフェースは以下のとおりです．

```assem:usr/src/libc/sys/stat.s
# error = stat(string, statbuf);

# char statbuf[36]

        .set    stat,18
.globl  _stat
.globl  cerror

_stat:
        .word   0x0000
        chmk    $stat
        bcc     noerror
        jmp     cerror
noerror:
        clrl    r0
        ret

```

コメントから，第二引数には36バイトのデータ(stat構造体のサイズ)を用意し，そのポインタを渡すことが想像できます．stat構造体の定義は以下になります．

```c:usr/include/stat.h
struct  stat
{
        dev_t   st_dev;
        ino_t   st_ino;
        unsigned short  st_mode;
        short   st_nlink;
        short   st_uid;
        short   st_gid;
        dev_t   st_rdev;
        off_t   st_size;
        time_t  st_atime;
        time_t  st_mtime;
        time_t  st_ctime;
};

```
ここで，dev_tやino_tなどの型はの定義のように定義されます．

```c:usr/include/sys/param.h
typedef unsigned short          ino_t;
typedef int             time_t;
typedef short           dev_t;
typedef int             off_t;

```

intは4バイト，shortは2バイトなので``struct stat``全体では30バイトということになります．

以下がstatの実体となります

```c:usr/src/sys/sys/sys3.c
/*
 * the stat system call.
 */
stat()
{
	register struct inode *ip;
	register struct a {
		char	*fname;
		struct stat *sb;
	} *uap;

	uap = (struct a *)u.u_ap;
	ip = namei(uchar, 0);
	if(ip == NULL)
		return;
	stat1(ip, uap->sb, (off_t)0);
	iput(ip);
}

```
引数のファイル名からnameiでinode番号を取得し，stat1を呼び出しています．

```c:usr/src/sys/sys/sys3.c
/*
 * The basic routine for fstat and stat:
 * get the inode and pass appropriate parts back.
 */
stat1(ip, ub, pipeadj)
register struct inode *ip;
struct stat *ub;
off_t pipeadj;
{
	register struct dinode *dp;
	register struct buf *bp;
	struct stat ds;

	iupdat(ip, &time, &time);
	/*
	 * first copy from inode table
	 */
	ds.st_dev = ip->i_dev;
	ds.st_ino = ip->i_number;
	ds.st_mode = ip->i_mode;
	ds.st_nlink = ip->i_nlink;
	ds.st_uid = ip->i_uid;
	ds.st_gid = ip->i_gid;
	ds.st_rdev = (dev_t)ip->i_un.i_rdev;
	ds.st_size = ip->i_size - pipeadj;
	/*
	 * next the dates in the disk
	 */
	bp = bread(ip->i_dev, itod(ip->i_number));
	dp = bp->b_un.b_dino;
	dp += itoo(ip->i_number);
	ds.st_atime = dp->di_atime;
	ds.st_mtime = dp->di_mtime;
	ds.st_ctime = dp->di_ctime;
	brelse(bp);
	if (copyout((caddr_t)&ds, (caddr_t)ub, sizeof(ds)) < 0)
		u.u_error = EFAULT;
}
```

stat1をみると，inodeやディスクから必要な情報を取得し，dsに格納したあと，copyout関数でubにコピーしているようです．なお，copyoutはこのことから，usr/src/sys/sys/locore.sにアセンブリ言語で記述されており，成功した場合0が返ってくることになっています．

statシステムコールの実装にあたっては，次のようにします．
- ファイル名から何らかの方法(JavaAPIなど)で取得できるファイルの属性情報を取得する．
- 取得できない属性(inode番号など)については，適当にもっともらしい値を作る．
- 取得した情報を，上で示したstat構造体のデータサイズに合致するようにメモリに書き込む．
- 成功した場合0，失敗の場合-1を返す．

## 実装例(Java)
```
case 0x12: { // stat
		int argnum = memory.readInt(reg[Cpu.ap]);
		int filep = memory.readInt(reg[Cpu.ap] + 4);
		int addr = memory.readInt(reg[Cpu.ap] + 8);
		
		int pos = memory.seekZero(filep);
		String fileName = new String(memory.rawRead(filep, (pos - filep)));
		Stat st = new Stat();		
		int r = vfs.dstat(fileName, st);            // JavaAPIを使用したファイル属性の取得				
		reg[Cpu.r0] = r;
		if (r == -1) {
			cpu.setCarry();
		} else {			                       // 32/Vのstat構造体に従ってメモリに書き出す
			memory.writeShort(addr, (short)(st.dev >> 16));
			addr += 2;
			memory.writeShort(addr, (short)(st.inode >> 16));
			addr += 2;
			memory.writeShort(addr, (short)(st.permission));
			addr += 2;
			memory.writeShort(addr, (short)(st.link));
			addr += 2;
			memory.writeShort(addr, (short)(st.uid));
			addr += 2;
			memory.writeShort(addr, (short)(st.gid));
			addr += 2;
			memory.writeShort(addr, (short)(st.rdev));
			addr += 2;
			addr = (addr + 3) & ~3;           // 4バイトアライメントのため，パディングする
			memory.writeInt(addr, st.size);
			addr += 4;
			memory.writeInt(addr, st.atime);
			addr += 4;
			memory.writeInt(addr, st.mtime);
			addr += 4;
			memory.writeInt(addr, st.ctime);			
			cpu.clearCarry();
		}
		break;
```
引数でファイル名と書き込むべきアドレスを受け取り，``vfs.dstat``を呼び出して``Stat st``に属性情報を保存します．その後，stat構造体のデータの並びに従ってメモリの適切な位置に書き込んでいきます．この時，shortとintのデータ境界が4バイトアライメントでなくなるかもしれないため，パディング処理が入ります．

```
public int dstat(String fileName, Stat st) {
	if (fileName == null) return -1;
	FileSystem fs = FileSystems.getDefault();
	Path path = fs.getPath(fileName);
	try {
		FileTime ftime = Files.getLastModifiedTime(path)		st.dev = getDev(path);
		st.inode = getInode(path);
		st.permission = createPermission(path);
		st.link = new Random().nextInt(1);
		st.uid = 501;
		st.gid = 20;
		st.size = (int)Files.size(path);
		st.rdev = 0;
		st.atime = (int)(ftime.toMillis() / 1000);
		st.mtime = st.atime;
		st.ctime = st.atime;				
	} catch (Exception e) {
		e.printStackTrace();
		return -1;
	}	
	return 0;
}
```
dstatでは極力JavaAPIを用いて属性情報を取得します．取得できないもの，あるいは特段意味のないものは適当な値を入れておきます(uidやgidnなど)．

## 確認プログラム
以下のプログラムをコンパイルし，実行してみます．

```c:stat.c
#include <sys/stat.h>
#include <stdio.h>

int main(void) {
	struct stat st;
	stat("a.out", &st);
	printf("dev_t = %d\n", st.st_dev);
	printf("ino_t = %d\n", (int)st.st_ino);
	printf("mode_t = %d\n", (int)st.st_mode);
	printf("nlink  = %d\n", (int)st.st_nlink);
	printf("uid_t = %d\n", (int)st.st_uid);
	printf("gid_t = %d\n", (int)st.st_gid);
	printf("size_t = %d\n", (int)st.st_size);
	printf("rdev = %d\n", (int)st.st_rdev);
	printf("a_time = %d\n", (int)st.st_atime);
	printf("m_time = %d\n", (int)st.st_mtime);
	printf("c_time = %d\n", (int)st.st_ctime);

	return 0;
}
```

これは，a.outの属性情報を取得するものなので，このプログラムをコンパイルしa.outを作成したあと，このa.outを実行してファイルサイズなどがきちんと取得できて入れば成功ということになります．
以下は上記実装の実行例です．uid=501, gid=20，rdev=0であり，実装例と一致しています．また， size_t=4356であり，ls -laで表示される結果とも一致します．

```
dev_t = 256
ino_t = 1389
mode_t = 33279
nlink  = 0
uid_t = 501
gid_t = 20
size_t = 4356
rdev = 0
a_time = 1471665734
m_time = 1471665734
c_time = 1471665734
```