chmod

概要
chmodシステムコールは，ファイルのパーミションを変更するシステムコールです．ファイルのパーミションには，READ, WRITE, EXECUTE属性が設定でき，それぞれowner, group, other単位で設定できます．

## chmod
chmodシステムコールは，第一引数にファイル名，第二引数に設定するパーミション情報をとります．そして，指定された通りに指定されたファイルのパーミションを変更し，成功した場合は0，失敗した場合は-1が返されます．

chmodシステムコールのインタフェースは以下の通りです．

```c:usr/src/sys/chmod.s
# error = chmod(string, mode);

        .set    chmod,15
.globl  _chmod

_chmod:
        .word   0x0000
        chmk    $chmod
        bcc     noerror
        jmp     cerror
noerror:
        clrl    r0
        ret
```

ファイル属性である，READ/WRITE/EXECUTEは1ビットで表現され，これらの操作が誰によってできるかによってOwner, Group, Otherの3種類に分類されます．そのため，8進数を用いて表現されることがあります．
例えば，07は2進数で``111``なので，READ/WRITE/EXECUTE全てできるということになります．
そして，この指定をOwner:Group:Other単位で行いますので，例えば0777と指定するとOwner/Group/Otherそれぞれがすべての操作を行うことができる，という意味になり，0770とすればOtherは何も出来ず，OwnerとGroupはすべての操作ができる，という意味になります．そして，この07の内訳ですが，(READ, WRITE, EXECUTE)の順に表現されます．例えば06の場合，READ/WRITEは可能だが，EXECUTEはできない，という意味になります．

```c:usr/src/sys/h/inode.h
(略)
#define IREAD   0400            /* read, write, execute permissions */
#define IWRITE  0200
#define IEXEC   0100
```

この結果から，次のように実装します．
・第二引数で受け取った数値から，Owner/Group/OtherごとにREAD/WRITE/EXECUTEビットがセットされているか確認
・JavaAPIを利用してファイル属性の変更
・処理が成功した場合は0を返す
・失敗した場合は-1を返す

## テストプログラム
以下のプログラムを作成し，VAXのコンパイラでコンパイルします．

```c:chmod.c
int main(void) {
	chmod("test", 0666);
	return 0;
}
```

このプログラムのテストのため，「test」というファイルを作成し，chmodコマンドなどでパーミションを変更しておきます

```
 $touch test
 $chmod 000 test
 $ls -la | grep test
  ----------   1 owner staff    6 Aug 20 14:17 test
```

この状態でプログラムを実行し，パーミションが変更されていることを確認します

```
 $ls -la | grep test
 -rw-rw-rw-   1 owner staff    6 Aug 20 14:17 test
```

## 実装例(Java)
```
	case 0xf: { // chmod
		int argnum = memory.readInt(reg[Cpu.ap]);
		int filep = memory.readInt(reg[Cpu.ap] + 4);
		int mode = memory.readInt(reg[Cpu.ap] + 8);
		
		int pos = memory.seekZero(filep);
		String fileName = new String(memory.rawRead(filep, (pos - filep)));
		String newPath = convertPath(fileName);
		int r = vfs.chmod(newPath, mode);
								
		reg[Cpu.r0] = r;
		if (r == 0) {
			cpu.clearCarry();
		} else {
			cpu.setCarry();
		}					
		break;	
	}
```

```java:vfs.chmod
private void chmod(final String path, int mode) {
	Set<PosixFilePermission> params = new HashSet<PosixFilePermission>();
	if ((mode & OWNER_READ) != 0) params.add(PosixFilePermission.OWNER_READ);
	if ((mode & GROUP_READ) != 0) params.add(PosixFilePermission.GROUP_READ);
	if ((mode & OTHER_READ) != 0) params.add(PosixFilePermission.OTHERS_READ);
		
	if ((mode & OWNER_WRITE) != 0) params.add(PosixFilePermission.OWNER_WRITE);
	if ((mode & GROUP_WRITE) != 0) params.add(PosixFilePermission.GROUP_WRITE);
	if ((mode & OTHER_WRITE) != 0) params.add(PosixFilePermission.OTHERS_WRITE);
		
	if ((mode & OWNER_EXEC) != 0) params.add(PosixFilePermission.OWNER_EXECUTE);
	if ((mode & GROUP_EXEC) != 0) params.add(PosixFilePermission.GROUP_EXECUTE);
	if ((mode & OTHER_EXEC) != 0) params.add(PosixFilePermission.OTHERS_EXECUTE);
		
	try {
		Files.setPosixFilePermissions(Paths.get(path), params);
	} catch (IOException e) {
			
		File f = new File(path);
		boolean result;
		if (((mode & OWNER_READ) | (mode & GROUP_READ) | (mode & OTHER_READ)) != 0) {
			f.setReadable(true);
		} else {
			f.setReadable(false);
		}
		result = (((mode & OWNER_READ) | (mode & GROUP_READ) | (mode & OTHER_READ)) != 0) ? f.setReadable(true, false) : f.setReadable(false, false);
		result = (((mode & OWNER_WRITE) | (mode & GROUP_WRITE) | (mode & OTHER_WRITE)) != 0) ?	f.setWritable(true, false) : f.setWritable(false, false);
		result = (((mode & OWNER_EXEC) | (mode & GROUP_EXEC) | (mode & OTHER_EXEC)) != 0) ? f.setExecutable(true, false) : f.setExecutable(false, false);
		}
```