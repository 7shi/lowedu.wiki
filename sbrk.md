sbrk

# 概要
sbrkシステムコールは，ヒープ領域を調整するシステムコールです．nmで利用されています．

## sbrk
sbrkのインタフェースは次のとおりです．

```asm:usr/src/libc/sys/sbrk.s
old = sbrk(increment);
sbrk gets increment more core, and returns a pointer
       to the beginning of the new core area
```

引数に変更したいバイト数を取り，返り値は変更前のオフセットであるような気配を感じます．

以下がsbrkの実体です．

```c:usr/src/sys/sys/sys1.c
/*
 * break system call.
 *  -- bad planning: "break" is a dirty word in C.
 */
sbreak()
{
    struct a {
        char    *nsiz;
    };
    register  n, d;
    register struct pt_entry *ptaddr;

    /*
     * set n to new data size
     * set d to new-old
     */

    n = btoc(((struct a *)u.u_ap)->nsiz);
    if(!u.u_sep)
        n -= ctos(u.u_tsize) * stoc(1);
    if(n < 0)
        n = 0;
    d = n - u.u_dsize;
    if(chksize(u.u_tsize, u.u_dsize+d, u.u_ssize))
            return;
    u.u_dsize += d;
    expand(d,P0BR);
    if (d>0) {      /* bigger */
        ptaddr = (struct pt_entry *)mfpr(P0BR);
        ptaddr += u.u_tsize + u.u_dsize - d;    /* point at first new page */
        while(d--)
           clearseg(ptaddr++->pg_pfnum);
    }
}

```

コメントから，nに新しいヒープのオフセット，dに変更前のヒープのオフセットが入っていそうです．
``expand``の呼び出しで調整しているようですが，詳しくはわかりません．そこで，ソースコードからではなく，
実際の動きから仕様を推定します．


##観察
以下のコードをsimhで実行します．

```c:sbrk.c
#include <stdio.h>

int a = 1;
int b;
int main(void) {
    printf("a = %x\n", &a);
    printf("b = %x\n", &b);
    printf("c = %x\n", sbrk(0));
    printf("c = %x\n", sbrk(0));
    printf("c = %x\n", sbrk(16));  —>16バイト増やしてみる
    printf("c = %x\n", sbrk(16));
    printf("c = %x\n", sbrk(16));
    printf("c = %x\n", sbrk(16));
    printf("c = %x\n", sbrk(16));
    printf("c = %x\n", sbrk(0));
    printf("c = %x\n", sbrk(0));
}
```
以下のような結果になりました．

```実行結果
a = c04
b = dc0
c = 11cc
c = 11cc
c = 11cc  —>16バイト増やしているが，返り値としては直前のsbrk(0)の値と同じ
c = 11dc  —>1つ前のsbrk(16)の結果が反映されている
c = 11ec
c = 11fc
c = 120c
c = 121c
c = 121c
```

このことから，sbrkの返り値は変更前のヒープのオフセットで間違いないことがわかります．

次に，sbrkの引数ですが，これはオフセットを指定するのではなく，差分を指定するとオフセットが返って
来ていることから，どこかで計算されているはずです．それを探してみます．

```asm:sbrk.s
        .set    break,17
.globl  _sbrk
.globl _end
.globl  cerror

        .align  1
_sbrk:
        .word   0x0000
        addl3   nd,4(ap),-(sp)  -> ndと4(ap)を加えてスタックに積む
        pushl   $1
        movl    ap,r3
        movl    sp,ap
        chmk    $break
        bcc     noerr1
        jmp     cerror
noerr1:
        movl    nd,r0           -> 旧ndをr0に代入 -> 結果をセット
        addl2   4(r3),nd        -> ndを変更している
        ret

nd:     .long   _end

```
この処理で，ndに引数4(ap)を加えてスタックに積んでいます．
さらに，エラーでない場合，r0にndを代入し，最後にndに値を変更しています．
この処理によって，返り値は旧ヒープのオフセットになっていることがわかります．

以上より，sbrkシステムコールの実装は次のようにすれば良ことがわかります．

・引数には実際に拡張するオフセットが入ってくる
・r0には旧オフセットを返す．

以上を実装し，先のsbrk.cを実行して同じ結果が得られるかどうか確かめます．

# 実装例(Java)

```Java:sbrk
	case 0x11: { // sbrk
		int argnum = memory.readInt(reg[Cpu.ap]);
		int limit = memory.readInt(reg[Cpu.ap] + 4);
		end = limit;
		cpu.clearCarry();
		break;
	}
```

返り値は強制的に``movl nd r0``で代入されるので，ここではCarryをクリアしているだけです．
