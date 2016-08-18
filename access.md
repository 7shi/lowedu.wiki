

# 概要
accessシステムコールは，ファイルの存在やファイルにしかるべきアクセス権があるか否かを確認するシステムコールです．確認できるアクセス権は，読みだし可能，書き込み可能，実行可能の3種類で，これに加え存在だけを確認することが出来ます．

## access
accessシステムコールは，第一引数にファイルのパス，第二引数にチェックしたいモードをとります．
ファイルの権限を確認するとき，呼び出し元プロセスのUID, GIDを利用して実行権限のチェックが行われます．
指定したモードの権限がある場合には0が返り，権限がない場合には-1が返されます．また，チェックするモードは
OR演算をすることで同時に確認できますが，その場合全てのモードに権限がある場合のみ0が返されます．

accessシステムコールのインタフェースは以下のとおりです．

```asm:usr/src/libc/access.s

# access(file, request)
#  test ability to access file in all indicated ways
#  1 - read
#  2 - write
#  4 - execute

        .set    access,33
.globl  _access

_access:
        .word   0x0000
        chmk    $access
        bcc     noerror
        jmp     cerror
noerror:
        ret

```

コメントから，第二引数の値が1の時には読み出し，2の時には書き込み，4の時には実行，の可否を確認することができそうです．また，このコメントにはありませんが，0の時には存在確認となります．

以下がaccessの実体となります．

```c:usr/src/sys/h/inode.h
(略)
#define IREAD   0400            /* read, write, execute permissions */
#define IWRITE  0200
#define IEXEC   0100

```

```c:usr/src/sys/sys/sys2.c
saccess()
{
	register svuid, svgid;
	register struct inode *ip;
	register struct a {
		char	*fname;
		int	fmode;
	} *uap;

	uap = (struct a *)u.u_ap;
	svuid = u.u_uid;
	svgid = u.u_gid;
	u.u_uid = u.u_ruid;
	u.u_gid = u.u_rgid;
	ip = namei(uchar, 0);
	if (ip != NULL) {
		if (uap->fmode&(IREAD>>6))
			access(ip, IREAD);
		if (uap->fmode&(IWRITE>>6))
			access(ip, IWRITE);
		if (uap->fmode&(IEXEC>>6))
			access(ip, IEXEC);
		iput(ip);
	}
	u.u_uid = svuid;
	u.u_gid = svgid;
}
```

これを見ると，ユーザIDとグループIDを一度保存し，nameiによってパス名からinodeを取得します．そしてそれぞれのモードの確認をした後，いかの示すaccessを実行し，最後に保存したユーザIDとグループIDを戻しています．


```c:usr/src/sys/sys/fio.c
access(ip, mode)
register struct inode *ip;
{
	register m;

	m = mode;
	if(m == IWRITE) {
		if(getfs(ip->i_dev)->s_ronly != 0) {
			u.u_error = EROFS;
			return(1);
		}
		if (ip->i_flag&ITEXT)		/* try to free text */
			xrele(ip);
		if(ip->i_flag & ITEXT) {
			u.u_error = ETXTBSY;
			return(1);
		}
	}
	if(u.u_uid == 0)
		return(0);
	if(u.u_uid != ip->i_uid) {
		m >>= 3;
		if(u.u_gid != ip->i_gid)
			m >>= 3;
	}
	if((ip->i_mode&m) != 0)
		return(0);

	u.u_error = EACCES;
	return(1);
}
```

これを見ると，uid=0(rootの場合)は問答無用で0を返しているのが分かります．それ以外の場合は，しかるべきuidとgidをチェックして`inode->mode&m`で権限があるか否かを確認していることが分かります．

今回の実装では，実装の誌安さからアクセス権の確認をrootがやることとして実装してしまいます．つまり，いかのように実装します．

- modeに0が渡された場合にはファイルの存在確認を行い，存在すれば0，存在しない場合は-1を返す．
- modeに1~7が指定された場合には存在確認を行い，存在すれば問答無用で1を返す．それ以外は-1を返す．
- 上記に当てはまらない場合は-1を返す


## 実装例(Java)

```Java:access
		case 0x21: { // access
			int argnum = memory.readInt(reg[Cpu.ap]);
			int filep = memory.readInt(reg[Cpu.ap] + 4);
			int mode = memory.readInt(reg[Cpu.ap] + 8);
						
			int pos = memory.seekZero(filep);
			String fileName = new String(memory.rawRead(filep, (pos - filep)));
			String newPath = convertPath(fileName);
			
			int r;						
			switch (mode) {
			case 0:
			case 1:
			case 2:
			case 3:
			case 4:
			case 5:
			case 6:
			case 7: {
				r = Files.exists(Paths.get(newPath)) == true ? 0 : -1;
				break;
			}				
			default: { 
				r = -1;
			}				
			}									
			if ((reg[Cpu.r0] = r) == 0) {
				cpu.clearCarry();
			} else {
				cpu.setCarry();
			}					
			break;
```
実装方針で示したように，modeが0~7までの場合はファイルの存在確認を行い，その結果(0または-1)を代入します．そして，0の場合はキャリーをクリア，-1の場合はキャリーをセットします．