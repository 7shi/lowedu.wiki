Open/Close/Readシステムコール

# 概要
Open/Close/Readシステムコールはよく利用されるシステムコールであるため，
実装ミスはあらゆるプログラムが動かない原因となります．そこでこれらのシステムコールを
使用する簡単なプログラムを実行できるようにインタプリタを拡張していきます．


##openシステムコール
openシステムコールは，開きたいファイル名と開くときのモードを指定すると，指定したモードでファイルを開き，そのファイルにアクセスするためのファイルディスクリプタ(非負の整数)を返します．この時返されるファイルディスクリプタの番号は，そのプロセスがその時点でオープンしていないファイルディスクリプタの最小値となっています．また，通常のUnixではファイルディスクリプタの0から2までは予め使われており，0:stdin, 1:stdout, 2:stderrとなっています．そのため，これらを閉じないかぎり，最初に開くファイルのファイルディスクリプタは3となります．
そして，このファイルディスクリプタはその後に続くシステムコール(readやseek等)で使われます．また，何らかの理由でファイルのオープンに失敗すると-1を返します．そして，errnoに適切なエラーコードが設定されます．

これは現在の一般的なopenシステムコールの仕様ですが，32/Vではどのどのようになっているのかを確認していきます．

openシステムコールのインタフェースは次の通りです．

```c:usr/src/libc/sys/write.s
file = open(string, mode)
file == -1 means error
```

以下がopenの実体ですが，openからopen1を呼び出しているのがわかります．
そして，``++uap->rwmode``とあることから，open1が呼び出されるときにはインクリメントされた後渡されます．

```c:usr/src/sys/sys/sys2.c
open()
{
  (略)
  open1(ip, ++uap->rwmode, 0);
}

open1(ip, mode, trf)
register struct inode *ip;
register mode;
{
    register struct file *fp;
    int i;
    if(trf != 2) {
       if(mode&FREAD)
          access(ip, IREAD);
       if(mode&FWRITE) {
          access(ip, IWRITE);
          if((ip->i_mode&IFMT) == IFDIR)
             u.u_error = EISDIR;
          }
    }
(略)
```
そして，open1に出てくる``FREAD``や ``IREAD``は以下のような定義である．

```c:usr/src/sys/h/file.h
/* flags */
#define FREAD   01
#define FWRITE  02
#define FPIPE   04
#define FMPX    010
#define FMPY    020
#define FMP     030
```

よって，``mode=0``はREAD，``mode=1``はFWRITEに対応することが予想できます．

これらのことから，openシステムコールの実装は以下になります．

- stringで受け取った文字列をもとにmodeに従ってファイルを開く
- mode=0なら読み込み用に，mode=1なら書き込み用にファイルを開く
- ファイルが存在し，実行に成功した場合はファイルディスクリプタの番号をint型で返す．
- 実行に失敗した場合は-1を返す


##closeシステムコール
closeシステムコールは，ファイルディスクリプタを引数に取り，そのディスクリプタをクローズします．
クローズされるとそのディスクリプタは再利用可能になり，次のopenシステムコール呼び出し時に利用できるようになります．正常にクローズできた場合は０を返し，何らかの理由で失敗した場合は-1が返ります．

また，後述するforkによって子プロセスを生成し，ディスクリプタが共有される場合は，親プロセスを含めた全てのプロセスでcloseが呼びされた時に初めて本当にクローズするようです．

closeシステムコールの定義は次のとおりです．

```c:usr/src/libc/sys/close.s
error =  close(file);
```

以下がcloseシステムコールの実体です．

```c:usr/src/sys/sys/sys2.c
close()
{
   register struct file *fp;
   register struct a {
      int     fdes;
   } *uap;

   uap = (struct a *)u.u_ap;
   fp = getf(uap->fdes);
   if(fp == NULL)
           return;
   u.u_ofile[uap->fdes] = NULL;
   closef(fp);
}

```

最後に``closef(fp)``を呼び出していることがわかります．このclosefpの定義は以下のとおりです．

```c:usr/src/slowsys/sys/fio.c
closef(fp)
register struct file *fp;
{
   register struct inode *ip;
   int flag;
   dev_t dev;
   register int (*cfunc)();
   (略)

```
実際にデバイスを叩いている感じがします．返り値を代入しているところが見つかりません．．．
しかしながら，``close``はPOSIX APIの1つなので，以下のように実装することにします．

- 引数で受け取ったファイルをclosesする
- 実行が成功した場合は0を返す．
- 実行が失敗した場合は-1を返す．

##read

readシステムコールは既に開いているディスクリプタからデータを読み出しバッファに格納します．
このシステムコールは3つの引数を取ります．第一引数で既に開いているファイルディスクリプタ，第二引数でバッファの先頭アドレス，第三引数で読み取るバイト数を指定します．処理が成功した場合，読み取ったバイト数を返し，失敗した場合は-1を返します．

readシステムコールの定義は次のとおりです．

```c:usr/src/libc/sys/read.s
nread = read(file, buffer, count);
nread ==0 means eof; nread == -1 means error
```

以下がreadシステムコールの実体です．

```c:usr/src/sys/sys/sys2.c
read()
{
   rdwr(FREAD);
}

rdwr(mode)
register mode;
{
    register struct file *fp;
    register struct inode *ip;
    (略)
    if((fp->f_flag&FPIPE) != 0) {
    (略)            
    } else {
    (略)            
        if(mode == FREAD)
            readi(ip);   // readiの呼び出し
    (略)
    }
    u.u_r.r_val1 = uap->count-u.u_count;  //結果を代入
}
```

```c:usr/src/slowsys/sys/rdwri.c
readi(ip)
register struct inode *ip;
{
    struct buf *bp;
    dev_t dev;
	(略)
	 if (n!=0) {
       iomove(bp->b_un.b_addr+on, n, B_READ);
     }
    (略)
}

iomove(cp, n, flag)
register caddr_t cp;
register n;
{
    register t;

    u.u_count -= n; // u.u_countから読み取ったバイト数を引く
    return;
}
```

これを見ると，``read``->``rdwr``->``readi``->``iomove``の順に呼ばれ，``iomove``
で``u.u_count -= n``されています．そして，``rdwr``では``uap->count - u.u_count``
が計算されて(指定された数読みきったらu.u_countは0になるはず)``u.u_r.r_val1``に代入
されています．

このことから，返り値は読み取ったバイト数であることがわかります．
従って，readの実装は

- 読み対象のファイルディスクリプタ，読み取り先のメモリ，読み取り予定バイト数を引数として受け取る．
- 読み込み対象から読み出し，メモリに格納する．
- 読み取り予定バイト数 - 実際に読み取ったバイト数を返す．
- エラーが起きた場合は-1を返す．

# 動作確認プログラム
次のプログラムが実行できることで，open/read/closeが正しく実装できていることを確認します．

```c:rw.c
main()
{	
	int fdr, fdw, n;
	char buf[256];
	fdr = open("rw.c", 0);
	fdw = open("output.txt", 1);
	n = read(fdr, buf, sizeof(buf));
	write(fdw, buf, n);
	close(fdr);
	close(fdw);	
	return 0;
}
```
このプログラム(rw.c)は，rw.cを開いて中身を読み取り，output.txtにそのまま書き出すプログラム
です．なお，このプログラムを実行するためにはoutput.txtを予め作成しておく必要があります．


# 実装例(Java)

## open

```Java:open
    case 5: {
    int argnum = memory.readInt(reg[Cpu.ap]);     // 引数の数を取得
    int filep = memory.readInt(reg[Cpu.ap] + 4);  // ファイルディスクリプタの取得
    int mode = memory.readInt(reg[Cpu.ap] + 8);   // モードの取得
    String fileName = 
    　　　new String(memory.rawRead(filep, (memory.seekZero(filep) - filep)));　// ファイル名の取得
			
    int fd = vfs.open(newPath, mode);　 // openの実行
    reg[Cpu.r0] = fd;               // 返り値をr0に設定
    if (fd == -1) {
        cpu.setCarry();                 // キャリーをセット
    } else {			
        cpu.clearCarry();               // キャリーをクリア
    }			
      break;
    }

	public int open(String fname, int mode) {
		String smode = "r";
		switch (mode) {     // modeの値によってrまたはrwどちらかで開きます．
		case 0: {
			smode = "r";
			break;
		}
		case 1: {
			smode = "rw";
			break;
		}
		default: {
			System.exit(1);
		}
		}		
		int fnum = getAvailable();		// 利用可能なファイルでいスクリプタを取得します．
		try {
			VFile vf = new VFile(fname); // ファイルを作ります．
			if (!vf.exists()) return -1; // 存在しない場合は-1でエラーとします．
			vf.open(fnum, smode);        // 指定されたモードでファイルを開きます．
			nodeMap.put(fnum, vf);　　　　// ファイルとファイルディスクリプタを関連付けます
			return fnum;			       // ファイルディスクリプタを返します．
		} catch (FileNotFoundException e) {
			return -1;
		}		
	}	
```

## close

```Java:close

	case 6: { // close
		int argnum = memory.readInt(reg[Cpu.ap]);
		int fd = memory.readInt(reg[Cpu.ap] + 4);
		int r = vfs.close(fd);	
				
		reg[Cpu.r0] = r;
		if (r == -1) {
		  cpu.setCarry();
		} else {		
		  cpu.clearCarry();		
		}
		break;
	}
	public int close(int fd) {
		VFile vf = nodeMap.remove(fd); // 受け取ったディスクリプタからファイルを取得します．
		if (vf == null) return 0;      // ファイルがない場合は0を返します．
		return vf.close();             // ファイルが存在する場合はcloseを呼び出し，その結果をそのまま返します．
```

## read

```Java:read
		case 3: { // read
		int argnum = memory.readInt(reg[Cpu.ap]);
		int fd = memory.readInt(reg[Cpu.ap] + 4);
		int addr = memory.readInt(reg[Cpu.ap] + 8);
		int len = memory.readInt(reg[Cpu.ap] + 12);
			
		int rlen = vfs.read(fd, rawmem, addr, len);			
		reg[Cpu.r0] = rlen;			
		if (rlen != -1) {
			cpu.clearCarry();
		} else {
			cpu.setCarry();
		}						
		break;
	}


    public int read(int fd, byte[] dst, int off, int len) {
		VFile vf = nodeMap.get(fd);  // 受け取ったディスクリプタからファイルを取得します
		if (vf == null)return -1;    // ファイルがない場合は-1を返してエラーとします．
		return vf.read(dst, off, len); //vf.readを実行し，結果をそのまま返します．
	}
```