creat/lseekシステムコールとfopen/fread/fwrite/fseek

# 概要
Unixには様々なシステムコールが用意されていますが，中にはそれらシステムコールを内部で使用し，プログラマにとって使いやすい関数を提供してくれる場合があります．例えば，文字などを標準出力に出力するprintfはデバッグなどに有用な関数ですが，内部でwriteシステムコールを使っています．このような関数は，通常OS開発者によってライブラリとして提供されています．そのライブラリをlibcと呼んでいます．
libcの中にはprintfだけでなく，fgetsやfputs, getcharなどがあります．
この中でも特にfopen/fread/fseek/fwriteは多用されるため，ここではこれらの関数を実行することを目的にします．これらの関数から推測できる通り，先頭文字"f"を削除するとそのままシステムコールの名前になります．そのため，これらの関数はシステムコールのラッパー関数と考えることができます．

一例として，以下にfopenの定義を示します．

```c:usr/src/libc/stdio/fopen.c
#include        <stdio.h>
#include        <errno.h>

FILE *
fopen(file, mode)
char *file;
register char *mode;
{
        extern int errno;
        register f;
        register FILE *iop;
        extern FILE *_lastbuf;

        for (iop = _iob; iop->_flag&(_IOREAD|_IOWRT); iop++)
                if (iop >= _lastbuf)
                        return(NULL);
        if (*mode=='w')
                f = creat(file, 0666);
        else if (*mode=='a') {
                if ((f = open(file, 1)) < 0) {
                        if (errno == ENOENT)
                                f = creat(file, 0666);
                }
                lseek(f, 0L, 2);
        } else
                f = open(file, 0);
        if (f < 0)
                return(NULL);
        iop->_cnt = 0;
        iop->_file = f;
        if (*mode != 'r')
                iop->_flag |= _IOWRT;
        else
                iop->_flag |= _IOREAD;
        return(iop);
}

```
この例を見ると，内部ではopenシステムコールが使われていることが分かりますが，それ以外にもcreatシステムコール，lseekシステムコールが使われていることがわかると思います．そのため，fopen関数を実行するには，この2つのシステムコールをまずは実装する必要があります．．

## creat
creatシステムコールは，指定されたファイル名とモードで新規にファイルを作ります．第一引数でファイル名を指定し，第二引数で作成するファイルモード(読み込みや書き込み)を指定します．正常に作成できた場合はopenシステムコールによってファイルを開き，そのファイルディスクリプタを返します．処理に失敗した場合は-1を返します．

creatシステムコールのインタフェースは次のとおりです．

```usr/src/libc/sys/creat.s

file = creat(string, mode);
file == -1 if error
```
そして，以下がcreatの実体です．

```c:usr/src/slowsys/sys/sys2.c
creat()
{
    register struct inode *ip;
    register struct a {
        char    *fname;
        int     fmode;
    } *uap;

    uap = (struct a *)u.u_ap;
    ip = namei(uchar, 1);
    if(ip == NULL) {
        if(u.u_error)
            return;
        ip = maknode(uap->fmode&07777&(~ISVTX));
        if (ip==NULL)
            return;
        open1(ip, FWRITE, 2);
    } else
        open1(ip, FWRITE, 1);
}
```

引数でファイル名のポインタ(fname)，モード(fmode)を受け取って，``makenode``を呼んでいることがわかります．
そして，その後open1を読んでいます．
以下が``makenode``の実体です．

```c:usr/src/slowsys/sys/iget.c
struct inode *
maknode(mode)
{
    register struct inode *ip;

    ip = ialloc(u.u_pdir->i_dev);
    if(ip == NULL) {
        iput(u.u_pdir);
        return(NULL);
    }
    ip->i_flag |= IACC|IUPD|ICHG;
    if((mode&IFMT) == 0)
        mode |= IFREG;
    ip->i_mode = mode & ~u.u_cmask;
    ip->i_nlink = 1;
    ip->i_uid = u.u_uid;
    ip->i_gid = u.u_gid;
    wdir(ip);
    return(ip);
}

/*
 * Write a directory entry with
 * parameters left as side effects
 * to a call to namei.
 */
wdir(ip)
struct inode *ip;
{

    u.u_dent.d_ino = ip->i_number;
    bcopy((caddr_t)u.u_dbuf, (caddr_t)u.u_dent.d_name, DIRSIZ);
    u.u_count = sizeof(struct direct);
    u.u_segflg = 1;
    u.u_base = (caddr_t)&u.u_dent;
    writei(u.u_pdir);
    iput(u.u_pdir);
}

```

どうやら，``makenode``でinodeを作り，``wdir``でディレクトリエントリを作成しているようです．

というわけで，creatシステムコールの実装は以下のようになります．

- stringで受け取った文字列をもとに，fmodeパーミションでファイルを作る
- fmodeパーミションをもとに，openシステムコールを呼び出す．
- 処理に成功した場合，ファイルディスクリプタを返す
- 失敗した場合は-1を返す．

## lseek
通常openシステムコールでファイルを開くと，ファイルの先頭から読み書きすることができます．しかし，場合によっては読み書き位置をずらしたい場合があります．例えばファイルに追記したい場合，現在書き込まれているデータの一番最後に書き込み位置をずらす必要があります．このような要求を実現するためのシステムコールがlseekです．lseekは，3つの引数取ります．第一引数で対象ファイルのファイルディスクリプタを取り，第二引数でオフセット(先頭から何バイトずらすか)を取ります．第三引数は"どこから"オフセットバイトずらすかを決めます．
この，"どこから"というのは，3種類指定でき，"ファイルの先頭から"，"現在のオフセットから"，"ファイルの差末尾から"が指定可能です．

lseekのインタフェースは次のとおりです．

```c:usr/src/libc/sys/lseek.s
error = lseek(file, offset, ptr);
```

lseekの実体は以下のとおりです．

```c:usr/src/sys/sys/sys2.c
seek()
{
    register struct file *fp;
    register struct a {
        int     fdes;
        off_t   off;
        int     sbase;
    } *uap;

    uap = (struct a *)u.u_ap;
    fp = getf(uap->fdes);
    if(fp == NULL)
        return;
    if(fp->f_flag&(FPIPE|FMP)) {
        u.u_error = ESPIPE;
        return;
    }
    if(uap->sbase == 1)
        uap->off += fp->f_un.f_offset;
    else if(uap->sbase == 2)
        uap->off += fp->f_inode->i_size;
    fp->f_un.f_offset = uap->off;
    u.u_r.r_off = uap->off;
}

```
これをみると，
``uap->sbase == 1``であればファイルの現在のオフセットを``uap->off``に追加．
``uap->sbase == 2``であればファイルの現在のサイズを``uap->off``に追加．
そして，``uap->off``をファイルのオフセット``fp->f_un.f_offset = uap->off;``に設定しています．
最後に，``u.u_r.r_off = uap->off;``として返り値を設定したオフセットにしています．
``u.u_r.r_off``は，以下のように共用体で定義されているので，返り値であることがわかります．

```c
struct  user
{
	(略)
    union {                         /* syscall return values */
        struct  {
           int     r_val1;
           int     r_val2;
         };
         off_t   r_off;
         time_t  r_time;
    } u_r;
```

というわけで，lseekの実装は次のようになります．

- 第一引数でファイルディスクリプタを受け取る
- 第二引数でオフセットを受け取る
- 第三引数でどこからのオフセットかを受け取る
	* 0: ファイルの先頭から
	* 1: ファイルの現在のオフセットから
	* 2: ファイルの末尾から
- 実行が成功したら変更後のオフセットを返す．
- エラーの場合は-1を返す．

##動作確認プログラム
次のプログラムを実行し，lseek/creatおよび，fopen/fread/fclose/fseekが正しく実行できることを
確認します．このプログラムの実行には，これまで実装したシステムコールだけではなく，そこで使われるVAXの命令をすべて正しく実装することが必要になります．

```c:frw.c
#include <stdio.h>
FILE *fp;
int inbuf[10];
main(argc, argv)
char **argv;
{
    int outbf[10]; 
    int i;
    for (i = 0; i < 10; ++i) {
        outbf[i] = i;
    }
    if((fp = fopen(output, "w+")) == NULL ) {
        printf("Error\n");
        exit(1);
    }
    fwrite(outbf, sizeof(int), 10, fp);
    fseek(fp, 0L, 0);
    fread(inbuf, sizeof(int), 10, fp);
    fclose(fp);
    for (i=0; i<10; i++)
        printf("%3d",inbuf[i]);
    printf("\n");
    return 0;
}

```

このプログラムは，1から10までの数値をint型でoutputというファイルに書き出し，fseekでオフセットを0に戻して
中身を読み取り，標準出力に出力します．
fopenの中でcreatシステムコールが実行され，fseekの中でlseekが実行されます．


# 実装例(Java)
##creat

```java:creat
case 8: { // creat
	int argnum = memory.readInt(reg[Cpu.ap]);    // 引数の数を取得
	int filep = memory.readInt(reg[Cpu.ap] + 4); // ファイル名が入ったアドレスを取得
	int mode = memory.readInt(reg[Cpu.ap] + 8);　 // モードを取得
	int pos = memory.seekZero(filep);
	String fileName = new String(memory.rawRead(filep, (pos - filep)));  // ファイル名を取得
	String newPath = convertPath(fileName);
	
	int fd = vfs.creat(newPath, mode);    // ファイルシステム(vfs)のcreatを呼び出す
	reg[Cpu.r0] = fd;                     // 結果を格納
	if (fd == -1) {
		cpu.setCarry();                   // 失敗の場合キャリーを立てる
	} else {			
		cpu.clearCarry();                 // 成功の場合キャリーをクリア
	}
	break;				
}

static final int readmask  = 0x124;
static final int writemask = 0x92;


public int creat(String fname, int mode) {
	int fd = -1;		
	try {
		VFile vf = new VFile(fname);		     
		if (!vf.exists()) {                  
			vf.creat();                      //ファイルが存在しなければ作る
			ddochmod(vf.getPath(), mode);    //chmodを実行する
		}
		int fmode = -1;
		if ((mode & readmask) != 0) ++fmode;   //ファイルモードを検査し，readableならfmodeをインクリメント
		if ((mode & writemask) != 0) ++fmode;  //ファイルモードを検査し，writableならfmodeをインクリメント				
		fd = open(fname, fmode);               // openシステムコール(を実現しているopenメソッド)を呼び出し
	} catch (Exception e) {
		e.printStackTrace();
		return -1;
	}				
	return fd;
}
	
```

ファイルシステムの実現にはJavaのRandomAccessFileを用いている．RandomAccessFileはファイルを作るとき
主にrまたはrwしか指定できず，書き込み専用(w)で開くことができない．そのため，開けるなら必ず読めるという
制御しかできない．これを踏まえ，``fmode``の処理ではreadビット，writeビットを検査し，openのread/write仕様
に合わせて調整している．

## lseek

```Java:lseek
case 0x13: { // lseek
	int argnum = memory.readInt(reg[Cpu.ap]);
	int fd = memory.readInt(reg[Cpu.ap] + 4);   // ファイルディスクリプタの取得
	int off = memory.readInt(reg[Cpu.ap] + 8);  // オフセットの取得
	int mode = memory.readInt(reg[Cpu.ap] + 12); // モードの取得
			
	long noff = vfs.lseek(fd, off, mode);       // ファイルシステムのlseekを呼び出す．
			
	if (noff == -1) {
		reg[Cpu.r0] = -1;
		cpu.setCarry();
	} else {
		reg[Cpu.r0] = (int)noff;
		cpu.clearCarry();
	}
	break;	
}

public long lseek(int fd, int offset, int mode) {
	VFile vf = nodeMap.get(fd);　       // ファイルを取得
	if (vf == null) {                   // ファイルがなければエラーを返す
		System.err.println("Cannot find target file " + fd);
		return -1;
	}
	
	return vf.lseek(offset, mode);      // ファイルのlseekを呼び出す
}

public long lseek(int offset, int mode) {
	try {
		long noffset = 0;
		switch(mode) {
		case 0:
			noffset = offset;                        // ファイルの先頭から
			break;
		case 1:
			noffset = rfile.getFilePointer() + offset; // 現在のオフセットから			break;
		case 2:
			noffset = rfile.length() + offset;       // ファイルの最後から
			break;
		default: {
			System.err.println("unsupported lseek mode in FSystem" + mode);
			System.exit(1);				
		}		
		}
		rfile.seek(noffset);					         // RandomAccessFile(rfile)のseekを呼び出す
		return noffset;
	} catch (Exception e) {
		e.printStackTrace();
		return -1;
	}		
}
```





