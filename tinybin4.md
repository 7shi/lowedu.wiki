# バイナリを作ろう

## C言語（printf）で"hello"

C言語で"hello"を出力するソースコードを書いてみましょう。

hello.c
```C
#include <stdio.h>
int main() {
    printf("hello\n");  // "hello"を出力する
    return 0;           // プログラムが問題なく終了したことをOSに通知する
}
```

```text
$ vaxcc hello.c
```

```text
$ vaxrun a.out
hello
```

```text
$ vaxdis a.out
magic = 00000108, text  = 00000b04, data   = 0000016c, bss    = 00000404
syms  = 00000300, entry = 00000000, trsize = 00000000, drsize = 00000000
[crt0.o]
start:
00000000: 00 00                    .word 0
00000002: c2 08 5e                 subl2 $8,sp
00000005: d0 ae 08 6e              movl 8(sp),(sp)
00000009: 9e ae 0c 50              movab 0xc(sp),r0
0000000d: d0 50 ae 04              movl r0,4(sp)
00000011: d5 80                    tstl (r0)+
00000013: 12 fc                    bneq 0x11
00000015: d1 50 be 04              cmpl r0,*4(sp)
00000019: 19 02                    blss 0x1d
0000001b: d5 70                    tstl -(r0)
0000001d: d0 50 ae 08              movl r0,8(sp)
00000021: d0 50 ef d8 0b 00 00     movl r0,0xc00<_environ>
00000028: fb 03 ef 0d 00 00 00     calls $3,0x3c<_main>
0000002f: dd 50                    pushl r0
00000031: fb 01 ef c8 07 00 00     calls $1,0x800<_exit>
00000038: bc 01                    chmk $1
（略）
[printf.o]
_printf:
00000058: 00 00                    .word 0
0000005a: c2 00 5e                 subl2 $0,sp
0000005d: df ef b9 0b 00 00        pushal 0xc1c
00000063: c1 08 5c 7e              addl3 $8,ap,-(sp)
00000067: dd ac 04                 pushl 4(ap)
0000006a: fb 03 ef 13 00 00 00     calls $3,0x84<__doprnt>
00000071: e1 05 ef b0 0b 00 00 05  bbc $5,0xc28,0x7e
00000079: ce 01 50                 mnegl $1,r0
0000007c: 11 02                    brb 0x80
0000007e: d4 50                    clrf r0
00000080: 04                       ret
（略）
```

もともとのhello.cは簡単なC言語のソースコードでしたが、ライブラリがリンクされることで複雑なバイナリコードになっています。
入門にはあまりに複雑過ぎるため、今回はもっと簡単なものから始めます。基礎を固めてから、このバイナリコードに挑戦してみましょう。

まずは、標準入出力のライブラリが必要なprintf()関数をやめて、直接システムコール（○ページで説明します）を呼び出すwriteで書き直して、バイナリコードの分析をしてみましょう。

## C言語（write）で"hello"

hello.c
```text
int main() {
	write(1, "hello\n", 6);
	exit(0);
}
```

```text
$ vaxcc hello.c
```

```text
$ vaxrun a.out
hello
```

```text
$ vaxdis a.out
magic = 00000108, text  = 0000008c, data   = 0000000c, bss    = 00000004
syms  = 00000110, entry = 00000000, trsize = 00000000, drsize = 00000000
[crt0.o]
start:
00000000: 00 00                    .word 0
00000002: c2 08 5e                 subl2 $8,sp
00000005: d0 ae 08 6e              movl 8(sp),(sp)
00000009: 9e ae 0c 50              movab 0xc(sp),r0
0000000d: d0 50 ae 04              movl r0,4(sp)
00000011: d5 80                    tstl (r0)+
00000013: 12 fc                    bneq 0x11
00000015: d1 50 be 04              cmpl r0,*4(sp)
00000019: 19 02                    blss 0x1d
0000001b: d5 70                    tstl -(r0)
0000001d: d0 50 ae 08              movl r0,8(sp)
00000021: d0 50 ef d8 01 00 00     movl r0,0x200<_environ>
00000028: fb 03 ef 0d 00 00 00     calls $3,0x3c<_main>
0000002f: dd 50                    pushl r0
00000031: fb 01 ef 28 00 00 00     calls $1,0x60<_exit>
00000038: bc 01                    chmk $1
0000003a: 00                       halt
0000003b: 00                       halt
_main:
0000003c: 00 00                    .word 0
0000003e: c2 8f 00 00 00 00 5e     subl2 $0,sp
00000045: dd 06                    pushl $6
00000047: dd 8f 04 02 00 00        pushl $0x204
0000004d: dd 01                    pushl $1
0000004f: fb 03 ef 1a 00 00 00     calls $3,0x70<_write>
00000056: dd 00                    pushl $0
00000058: fb 01 ef 01 00 00 00     calls $1,0x60<_exit>
0000005f: 04                       ret
[exit.o]
_exit:
00000060: 00 00                    .word 0
00000062: fb 00 ef 03 00 00 00     calls $0,0x6c<__cleanu>
00000069: bc 01                    chmk $1
0000006b: 00                       halt
__cleanu:
0000006c: 00 00                    .word 0
0000006e: 04                       ret
0000006f: 00                       halt
[write.o]
_write:
00000070: 00 00                    .word 0
00000072: bc 04                    chmk $4
00000074: 1e 06                    bcc 0x7c
00000076: 17 ef 04 00 00 00        jmp 0x80<cerror>
0000007c: 04                       ret
0000007d: 00                       halt
0000007e: 00                       halt
0000007f: 00                       halt
[cerror.o]
cerror:
00000080: d0 50                    .word 0x50d0
00000082: ef 85 01 00 00           extzv (r5)+,$1,$0,$0
00000087: ce 01 50                 mnegl $1,r0
0000008a: 04                       ret
0000008b: 00                       halt

```

先ほどよりは簡単なバイナリコードになっていますが、はじめてのバイナリコードにしては、まだ少し長いと感じるのではないでしょうか。

よく見てみると、writeシステムコールを実行するための記述が_write:サブルーチンとして呼び出されています。
これをサブルーチン呼び出しではなく、直接システムコールを実行するように書き直すことで、もう少し簡単なバイナリコードを作ってみましょう。

## アセンブリ言語で"hello"

アセンブリ言語はCPUによって異なります。今回はVAXです。
ライブラリを使わずにhelloを標準出力するソースコードを書いてみましょう。

なお、アセンブリ言語の文法はアセンブラによって方言がありますが、このアセンブラでは#はコメントです。

write.s
```text
#-----------------------------
# text セクション
#-----------------------------
.text

# エントリマスク
.word 0

# write(1, hello, 6);
movl $args1, ap
chmk $4

# exit(0);
movl $args2, ap
chmk $1

#-----------------------------
# data セクション
#-----------------------------
.data

# ロングワード(1, ラベルhelloのアドレス, 6)
args1: .long 3, 1, hello, 6

# ロングワード(0)
args2: .long 1, 0

# バイト(0x68,0x65,0x6c,0x6c,0x6f,0x0a)
hello: .byte 'h, 'e, 'l, 'l, 'o, 10

#最終行は必ず改行する
```

このソースコードの内容については、バイナリコードを作った後で説明します。
まず、バイナリコードを作って分析をする準備をしましょう。

アセンブリ言語のソースコードを実行ファイルに変換するためにアセンブルして実行してみます。
ライブラリを使っていないので、リンクは不要です。

```text
$ vaxas write.s
```

```text
$ vaxrun a.out
hello
```

```text
$ vaxdis a.out
magic = 00000108, text  = 00000014, data   = 00000020, bss    = 00000000
syms  = 00000000, entry = 00000000, trsize = 00000000, drsize = 00000000
00000000: 00 00                    .word 0
00000002: d0 8f 00 02 00 00 5c     movl $0x200,ap
00000009: bc 04                    chmk $4
0000000b: d0 8f 10 02 00 00 5c     movl $0x210,ap
00000012: bc 01                    chmk $1
```
