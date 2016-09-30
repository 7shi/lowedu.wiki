# 簡単な仮想マシンを作ろう（準備）

さて、ここまで仮想マシンを構成する要素を説明してきました。
メモリ、レジスタ、PSLの定義の実装までできましたね。
Brainf\*ckではこの後、プログラムを実行する処理を書いていましたが、VAXのバイナリはBrainf\*ckのプログラムよりも複雑なので、いくつか手順を踏んでいきましょう。

## 仮想マシンで実行するバイナリ

まず、簡単なバイナリを分析して動かすところからはじめてみます。

そのために、サンプルとなるバイナリを準備します。

### C言語をコンパイルして作成したバイナリ

実は、前章で作成したa_c.outははじめて仮想マシンを作る場合の実行対象プログラムとしては複雑すぎます。

バイナリの複雑さを確認するために、**逆アセンブラ**でバイナリをアセンブリ言語に変換してみます。

逆アセンブラというのは、機械語で書かれているバイナリをアセンブリ言語に変換するプログラムです。
先ほどバイナリエディタで機械語を書いてバイナリファイルを作成したことからわかるように、バイナリには機械語が直接書かれています。
そのため、バイナリの機械語部分は、機械語に1対1対応するアセンブリ言語に変換することができます。
アセンブリ言語から機械語に変換するプログラムをアセンブラと呼びましたが、機械語からアセンブリ言語への変換を行うプログラムはアセンブラの逆であるという意味で逆アセンブラと呼ばれるのです。

### vaxdis

VAXの逆アセンブラは**vaxdis**コマンドです。
コマンドの引数に逆アセンブル対象のバイナリファイル名を指定することで、逆アセンブルすることができます。

```text
$ vaxdis [バイナリファイル名]
```

a_c.outを逆アセンブルしてみましょう。
結果が見づらい場合は、標準出力としてテキストファイルを指定することで、出力結果をテキストファイルに出力することができます。

```text
$ vaxdis [バイナリファイル名] > [出力ファイル名]
```

ここでは、MSYS2に逆アセンブル結果を表示してみます。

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

もともとのhello.cは簡単なC言語のソースコードでしたが、逆アセンブル結果は複雑なアセンブリになっています。
これは、C言語のソースをコンパイルすると様々なライブラリが一つのバイナリにまとめられるためです。

## シンボル情報を削除しよう

コンパイラやアセンブラで作成したバイナリには、関数や変数の位置を示す**シンボル**という情報が付加されています。
これは、デバッグや解析を行う際に、どこが関数や変数の該当箇所なのか調べるために使用します。
メモリ上には、関数や変数の名前は書き込まれておらず、0or1の2値が並んでいるだけなので、シンボルがないとどこから関数や変数が始まっているのかわからないのです。

なお、シンボルがなくてもプログラムの動作には支障はありません。
従って、開発時にはデバッグのためシンボルを付けておき、完成品をバイナリ配布する際には、ファイルサイズを縮小するためシンボルを取り除く運用方法が一般的です。
また、ソース非公開の商用製品の場合、内部構造を解析されにくくする意図もあります。

シンボル情報は重要な情報ではありますが、ファイルサイズが大きくなるため、仮想マシンでバイナリを実行する上ではシンボル情報がない方が扱いやすいシーンが多いでしょう。
そのため、シンボル情報を削除してファイルサイズを縮小したバイナリを作成します。

### vaxnm

まず、シンボル情報を削除する前に、シンボル情報とはどんな情報であるかを確認してみましょう。

VAXの仮想マシンでシンボル情報を見るためには、**vaxnm**コマンドを使います。 vaxnmコマンドの形式は以下の通りです。
コマンドの引数に対象のバイナリファイル名を指定することで、シンボル情報を見ることができます。

```text
$ vaxnm [バイナリファイル名]
```

a.outのシンボル情報を見てみましょう。

```text
$ vaxnm a.out
00000200 d args1
00000210 d args2
00000218 d hello
```

この表記は、左から順に以下の内容を表します。

* 関数や変数が始まるメモリの位置（16進数表記）
* シンボルの種類（代表的な種類）
    * Aは絶対値
    * Bは初期値を持たない変数
    * Dはdataセクションで定義された変数
    * Tはtextセクションで定義された関数
※大文字はグローバル、小文字はローカルであることを示します
* シンボル名
    * アセンブリでラベルを書いた場合はラベルの名称がそのままシンボル名として表示されます。

args1はメモリの0x200番地、args2は0x210番地、helloは0x218番地から始まることがわかります。

また、試しにa_c.outも同じようにシンボル情報を表示してみましょう。

```text
$ vaxnm a_c.out
00000000 a .F1
00000000 a .R1
00000782 T __cleanu
00000084 T __doprnt
00000668 T __flsbuf
00000c0c D __iob
00000d4c D __lastbu
00000f6c B __sibuf
00000d6c B __sobuf
000005b4 T __strout
00000a5d T _brk
00000a74 T _close
00001170 B _end
00000c00 D _environ
0000116c B _errno
00000800 T _exit
000007a6 T _fclose
00000734 T _fflush
00000976 T _free
00000abe T _gtty
00000ad8 T _ioctl
00000a84 T _isatty
0000003c T _main
0000080c T _malloc
00000058 T _printf
00000994 T _realloc
00000a30 T _sbrk
00000aa4 T _stty
00000ae8 T _write
00000af8 T cerror
00000af8 t cerror.o
00000a74 t close.o
00000000 t crt0.o
0000080c t data.o
00000084 t doprnt.o
00000001 a exit
00000800 t exit.o
00000668 t flsbuf.o
0000003c t hello.o
00000ad8 t ioctl.o
00000a84 t isatty.o
0000080c t malloc.o
00000058 t printf.o
00000a30 t sbrk.o
00000000 T start
000005b4 t strout.o
00000aa4 t stty.o
00000ae8 t write.o
```

さきほどの簡単なバイナリに比べて、多くのシンボルが埋め込まれています。
例えば、main関数がメモリのどこにあるのかを調べようとした場合、逆アセンブル結果からアセンブリの内容を解読するのではなく、シンボル情報から調べればすぐにメモリの0x3c番地であることがわかります。

これからはじまる仮想マシンの作成でもシンボル情報は重要な情報です。
適宜、a.outのシンボル情報を参照するので、シンボル情報は保存しておきましょう。


このバイナリファイルを実行対象するのは複雑過ぎるため、今回はもっと簡単なものから始めます。
基礎を固めてから、このバイナリコードに挑戦してみましょう。

### C言語をコンパイルして作成したバイナリ２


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


### アセンブリ言語をアセンブルして作成したバイナリ

アセンブリ言語で、helloを出力するプログラムを書いてみましょう。

### セクション

VAXのアセンブリは、"機械語の命令を書く部分"と"初期値を持つ変数を書く部分"にわけて書きます。
これを**セクション**と呼びます。
それぞれ、"機械語の命令を書く部分"は**.text**、"初期値を持つ変数を書く部分"は**.data**と書きあらわします。

アセンブリの中では、以下のように記述します。

```text
#-----------------------------
# text セクション
#-----------------------------
.text

# 機械語の命令を書く部分

#-----------------------------
# data セクション
#-----------------------------
.data

# 初期値を持つ変数を書く部分
```

### vaxas

実際にアセンブリファイルをアセンブルして実行してみましょう。
まず、以下の内容をhello.sというファイル名で保存します。
アセンブリファイルの拡張子は小文字のsです。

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

次に、ファイルをアセンブルして実行します。

### vaxas

VAXの仮想マシンを用いずに直接VAXのアセンブリファイルをアセンブルする場合は、**vaxas**コマンドを利用します。
コマンドの引数にアセンブル対象のアセンブリファイル名を指定することで、アセンブルすることができます。

```text
$ vaxas [アセンブリファイル名]
```

出力ファイル名を指定する場合は、-oオプションをつけて以下のように指定します。

```text
$ vaxas [アセンブリファイル名] -o [出力ファイル名]
```

hello.sをアセンブルしてみましょう。
ここでは、出力ファイル名は指定せず、デフォルトのファイル名で作成します。

```text
$ vaxas hello.s
```

hello.sと同じディレクトリにa.outが作成されたことを確認してください。
このa.outが実行ファイルです。
出力ファイル名を指定しない場合、一般に実行ファイルは、a.outという名称で作成されます。

機械語と同じように実行してみましょう。

```text
$ vaxrun a.out
hello
```

"hello"という文字が表示されることを確認してください。
アセンブルして作成したa.outは、先ほどバイナリエディタを用いて作成した機械語のプログラムと同等のプログラムです。






前章でアセンブルして作成したa.outをC言語の場合と同様に逆アセンブルしてみます。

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

こちらは、機械語とアセンブリ言語が1対1対応しているので、アセンブリとして書いたままの内容が出力されています。
命令自体も5行しかないので、はじめての仮想マシンとしては実行対象にしやすそうです。

今回はこのバイナリを実行対象として仮想マシンを作ってみましょう。

## シンボル情報を削除しよう

コンパイラやアセンブラで作成したバイナリには、関数や変数の位置を示す**シンボル**という情報が付加されています。
これは、デバッグや解析を行う際に、どこが関数や変数の該当箇所なのか調べるために使用します。
メモリ上には、関数や変数の名前は書き込まれておらず、0or1の2値が並んでいるだけなので、シンボルがないとどこから関数や変数が始まっているのかわからないのです。

なお、シンボルがなくてもプログラムの動作には支障はありません。
従って、開発時にはデバッグのためシンボルを付けておき、完成品をバイナリ配布する際には、ファイルサイズを縮小するためシンボルを取り除く運用方法が一般的です。
また、ソース非公開の商用製品の場合、内部構造を解析されにくくする意図もあります。

シンボル情報は重要な情報ではありますが、ファイルサイズが大きくなるため、仮想マシンでバイナリを実行する上ではシンボル情報がない方が扱いやすいシーンが多いでしょう。
そのため、シンボル情報を削除してファイルサイズを縮小したバイナリを作成します。

これからはじまる仮想マシンの作成でもシンボル情報は重要な情報です。
適宜、a.outのシンボル情報を参照するので、シンボル情報は保存しておきましょう。

### vaxstrip

それでは、シンボル情報を削除します。

シンボル情報を削除するコマンドは、**vaxstrip**コマンドです。
コマンドの引数にバイナリファイル名を指定することで、シンボル情報を削除することができます。

```text
$ vaxstrip [バイナリファイル名]
```

a.outのシンボル情報を削除します。

```text
$ vaxstrip a.out
```

シンボル情報が削除されたことを確認するために、vaxnmコマンドでシンボル情報を確認します。

```text
$ vaxnm a.out
nm: a.out-- no name list
```

シンボル情報が削除されていることが確認できました。

# 簡単な仮想マシンを作ろう（実装）

## バイナリダンプ

仮想マシンを作成する第一段階として、バイナリの内容を表示するプログラムを作ってみましょう。
このバイナリの内容を表示することを**バイナリダンプ**と言います。
16進数で表示した場合、バイナリエディタでの表示と同じものになります。

### hexdump

まず、お手本となるバイナリダンプを出力します。

バイナリの内容を表示するためには、**hexdump**コマンドを使います。
hexdumpに-Cオプションを付けることで16進数とアスキーコードで表示することができます。

```text
$ hexdump -C [バイナリファイル名]
```

a.outのバイナリを16進数とアスキーコードで表示してみます。

```text
$ hexdump -C a.out
00000000  08 01 00 00 14 00 00 00  20 00 00 00 00 00 00 00  |........ .......|
00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000020  00 00 d0 8f 00 02 00 00  5c bc 04 d0 8f 10 02 00  |........\.......|
00000030  00 5c bc 01 03 00 00 00  01 00 00 00 18 02 00 00  |.\..............|
00000040  06 00 00 00 01 00 00 00  00 00 00 00 68 65 6c 6c  |............hell|
00000050  6f 0a 00 00                                       |o...|
00000054
```

この表記は、左から順に以下の内容を表します。

* バイナリの位置（16進数表記）
* バイナリの内容（16進数表記）
* バイナリのそれぞれのbyteをアスキーコードに変換したもの

バイナリエディタでもa.outを開いてみましょう。
同じ内容が表示されていることがわかります。

### 作ってみよう

それでは、16進数とアスキーコードでバイナリダンプするプログラムを作ってみましょう。

どのような作り方をしても良いのですが、以下に作り方の一例を示します。

1. 最初に、a.outをjava.nio.file.Files.readAllBytes()を使ってbyte配列として読み込みます。

2. 読み込んだbyte配列を繰り返し文を使って1byteずつ処理していきます。

* 1行は16byte表示なので、繰り返し回数が16で割り切れる場合はバイナリの位置を16進数で表示します。
* 処理対象のbyteを16進数で出力します。
* 16で割った場合にあまりが15の場合はアスキー文字列を表示します。

javaでの実装例
```java
import java.io.File;
import java.io.IOException;

public class BinDump {

    public static void main(String[] args){
    
        byte[] aout = null; //a.outを格納する変数
    
        //a.outからすべてのバイトを読み取り、byte配列に読み込む
        try {
            aout = java.nio.file.Files.readAllBytes(Paths.get(args[0]));
        } catch (IOException e) {
            e.printStackTrace();
        }
        
        printBin(aout, 0, aout.length);
    }
    
    /*
     * バイナリを出力する関数
     */
    public static void printBin(byte[] b,int start,int end){

        StringBuffer c = new StringBuffer(); //アスキー文字を格納する変数

        int i;
        for(i=start;i<end;i++) {
            //バイナリの位置（16進数表記）
            if(i%16 == 0) System.out.printf("%08x ",i);
            //バイナリの内容（16進数表記）
            System.out.printf("%02x ",b[i]);
            
            //制御文字の場合は"."、制御文字以外の場合はアスキー文字に変換した文字をセット
            if(b[i] < 33 || b[i] > 126){
                c.append(".");
            }else{
                c.append((char)b[i]);
            }

            //バイナリのそれぞれのbyteをアスキーコードに変換したもの
            if(i%16 == 15){
                printChar(c);
            }
        }

        //最終行が15byte以下の場合
        if(((i-1)%16) < 15){
        
            //表示位置を合わせるために空白で埋める
            for(;((i-1)%16)<15;i++){
                System.out.print("   ");
            }

        //バイナリのそれぞれのbyteをアスキーコードに変換したもの
            printChar(c);
        }
    }
    
    /*
     * バイナリのそれぞれのbyteをアスキーコードに変換したものを出力する関数
     */
    public static void printChar(StringBuffer c){
        System.out.print(c);
        System.out.print("\n");
        c.delete(0, c.length());
    }
}
```

## メモリダンプ

次に、バイナリをメモリに読み込む部分を作ります。
このメモリへの読み込み方を**メモリマップ**と言います。

### メモリマップ

シンボル情報を削除したバイナリは、大きく以下の部分にわけられます。

* ヘッダ
ヘッダにはバイナリのメタ情報が設定されています。VAXの実行ファイル形式では、ファイル先頭から32byteです。
* textセクション
機械語の命令が書かれています。ファイルの33byte目からはじまります。
* dataセクション
初期値を持つ変数をが書かれています。textセクションの直後からはじまります。

後ほど詳しく見ていきますが、ここでいうtextセクションとdataセクションは、アセンブリのtextセクションとdataセクションに対応しています。

これを図で表すと次のようになります。

![バイナリの要素](https://dl.dropboxusercontent.com/u/70189406/binary.png)

VAXはバイナリをtextセクションとdataセクションにわけてメモリに読み込みます。

まず、textセクションをメモリのアドレス0番地から順に読み込んでいきます。
そして、textセクションの読み込みが終わると、dataセクションはその直後のアドレスに読み込むのではなく、直後の0x200で割り切れる番地に読み込みます。

例えば、textセクションが0x100番地までであれば、dataセクションは0x200番地から読み込み、textセクションが0x300番地までであれば、dataセクションは0x400番地から読み込みます。

![メモリマップ](https://dl.dropboxusercontent.com/u/70189406/padding.png)

dataセクションはtextセクションの直後の0x200で割り切れる番地から、ということは、つまり、textセグメントの領域は必ず0x200の単位で確保されると言うことができます。
この例だとtextセグメントのサイズは0x14ですが、メモリ上では0x200のサイズの領域が確保されています。

なお、メモリマップを見るとわかるように、ヘッダはメモリには読み込まれません。
これは、実行ファイルのヘッダは、実行ファイルの形式などを示すために設定されている部分なので、CPUがプログラムを実行する時には使われないためです。

以下にVAXのメモリマップをjavaで実装した例を示します。

javaでの実装例
```java
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.file.Paths;
import java.util.Arrays;

public class FileDump {

	static Memory memory; //メモリ
	
    public static void main(String[] args){
    	//a.out
    	byte[] aout = null;
    	
    	//a.outからすべてのバイトを読み取り、byte配列に読み込む
    	try {
    		aout = java.nio.file.Files.readAllBytes(Paths.get(args[0]));
		} catch (IOException e) {
			e.printStackTrace();
		}
        
        int headerSize = 32; //headerのサイズ
        byte header[] = Arrays.copyOfRange(aout, 0,headerSize); //header(a.outの0byte～32byte)

        //ヘッダ出力
        for(int i=0; i<header.length;i++){
        	System.out.printf("%02x ", header[i]);
        	if(i%16 == 15) System.out.print("\n");
        }

        int textSize  = get4byte(Arrays.copyOfRange(header, 4, 8)); //textセクションのサイズ(headerの4byte～7byte(リトルエンディアン))
        int dataSize  = get4byte(Arrays.copyOfRange(header, 8, 12)); //dataセクションのサイズ(headerの8byte～11byte(リトルエンディアン))
    	
    	int textSizeMem = (textSize + 0x1ff) - ((textSize + 0x1ff) % 0x200); //メモリ上のtextセクションのサイズ
    	int dataSizeMem = (dataSize + 0x1ff) - ((dataSize + 0x1ff) % 0x200); //メモリ上のdataセクションのサイズ
    	
        memory = new Memory(textSizeMem+dataSizeMem); //メモリ
        
        //a.outのtextセグメントをメモリに格納する
        memory.loadToMemory(aout, headerSize, 0, textSize);
        //a.outのdataセグメントをメモリに格納する
        memory.loadToMemory(aout, headerSize + textSize, textSizeMem,dataSize);

    	//メモリを出力
        for(int i=0; i<memory.getMemory().length;i++){
        	System.out.printf("%02x ", memory.getMemory()[i]);
        	if(i%16 == 15) System.out.print("\n");
        }
    }
    
    /*
     * 4byteをリトルエンディアンで取得
     */
    public static int get4byte(byte[] b){
        return ByteBuffer.wrap(b).order(ByteOrder.LITTLE_ENDIAN).getInt();
    }
    
    /*
     * 出力用関数
     */
    public static void print(byte[] b){
    	for(int i=0;i<b.length;i++){
   	    	if(i%16 == 0) System.out.print("\n");
   	    	System.out.printf("%02x ",b[i]);
    	}
    	System.out.print("\n");
    }
}
class Memory{
    static byte[] memory;

    Memory(int size){
        memory = new byte[size];
    }

    void loadToMemory(byte[] src, int srcPos,int destPos, int length){
        System.arraycopy(src,srcPos,memory,destPos,length);
    }
    
    byte[] getMemory(){
    	return memory;
    }
}
```

※Arrays.copyOfRange(byte[] original, int from, int to)

指定された配列（original）の指定された範囲（from～to）を新しい配列にコピーします。

※System.arraycopy(Object src, int srcPos, Object dest, int destPos, int length) 

指定位置（srcPos）で開始する指定ソース配列（src）から、転送先配列（dest）の指定位置（destPos）に指定の長さ（length）分の配列をコピーします。

次に、メモリの内容を表示するプログラムを使って、バイナリをメモリに読み込んだ時点のメモリの内容を確認します。
このメモリの内容を表示することを**メモリダンプ**と言います。

### vaxmem 

メモリの内容を表示するためには、**vaxmem**コマンドを使います。

```text
$ vaxmem [バイナリファイル名]
```

a.outのバイナリをメモリに読み込んだだ時点のメモリの内容を表示してみます。

```text
$ vaxmem a.out
magic = 00000108, text  = 00000014, data   = 00000020, bss    = 00000000
syms  = 00000000, entry = 00000000, trsize = 00000000, drsize = 00000000
.text
00000000  00 00 d0 8f 00 02 00 00  5c bc 04 d0 8f 10 02 00  ........\.......
00000010  00 5c bc 01                                       .\..
.data
00000200  03 00 00 00 01 00 00 00  18 02 00 00 06 00 00 00  ................
00000210  01 00 00 00 00 00 00 00  68 65 6c 6c 6f 0a 00 00  ........hello...
```

1行目、2行目には、ヘッダに書き込まれている情報が表示されます。
ヘッダにはバイナリのメタ情報が設定されているのでした。
VAXで使われているファイルの形式では、ヘッダはバイナリの先頭32byteで、先頭から4byteごとに以下の内容を示しています。

* マジックナンバー（ファイルの種類）
* textセクションのサイズ
* dataセクションのサイズ
* bssセクションのサイズ
* シンボルテーブルのサイズ
* プログラムの実行開始アドレス
* テキスト再配置情報のサイズ
* データ再配置情報のサイズ

ここで重要なのは、2番目のtextセクションのサイズと、3番目のdataセクションのサイズです。
メモリダンプを作成する際に使うことになりますので、ヘッダに書かれていることを覚えておいてください。

3行目から5行目はtextセクションの内容、6行目から9行目はdataセクションの内容が表示されます。
それぞれ左から以下の内容を示しています。

* メモリアドレス（16進数表記）
* メモリに格納されている内容（16進数表記）
* メモリに格納されている内容をアスキーコードに変換したもの

dataセクションのメモリアドレスが、textセクション直後のアドレスからはじまっているのではなく、0x200からはじまっていることを確認してください。

ここで、vaxnmで表示したシンボル情報を思い出してみましょう。

```text
$ vaxnm a.out
00000200 d args1
00000210 d args2
00000218 d hello
```

dataセクションのargs1は0x200と示されています。
a.outのdataセクションは0x200からはじまるので、その先頭の変数であるargs1がはじまるのも0x200番地なのです。

参考までに、このメモリマップを図で表すと以下のようになります。

![メモリマップ](https://dl.dropboxusercontent.com/u/70189406/bin-mem.png)

あわせて、バイナリダンプとメモリダンプの対応を見て、バイナリがどのように読み込まれているのか確認してみましょう。

![実行ファイルとメモリ](https://dl.dropboxusercontent.com/u/70189406/f-m.png)

### 作ってみよう

バイナリをメモリマップ通りにメモリに読み込み、メモリダンプを出力するプログラムを作ってみましょう。

例を以下に示します。

```java
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.file.Paths;
import java.util.Arrays;

public class MemoryDump {

	static Memory memory; //メモリ
	
    public static void main(String[] args){

        byte[] aout = null; //a.outを格納する変数

        //a.outからすべてのバイトを読み取り、byte配列に読み込む
        try {
            aout = java.nio.file.Files.readAllBytes(Paths.get(args[0]));
        } catch (IOException e) {
            e.printStackTrace();
        }

        int headerSize = 32; //headerのサイズ
        byte header[] = Arrays.copyOfRange(aout, 0,headerSize); //header(a.outの0byte～32byte)

        int magicNum  = get4byte(Arrays.copyOfRange(header, 0, 4)); //マジックナンバー(headerの0byte～6byte(リトルエンディアン))
        int textSize  = get4byte(Arrays.copyOfRange(header, 4, 8)); //textセクションのサイズ(headerの4byte～7byte(リトルエンディアン))
        int dataSize  = get4byte(Arrays.copyOfRange(header, 8, 12)); //dataセクションのサイズ(headerの8byte～11byte(リトルエンディアン))
        int bssSize   = get4byte(Arrays.copyOfRange(header, 12, 16)); //bssセクションのサイズ(headerの12byte～15byte(リトルエンディアン))
        int symsSize  = get4byte(Arrays.copyOfRange(header, 16, 20)); //シンボルテーブルのサイズ(headerの16byte～19byte(リトルエンディアン))
        int entryAddr = get4byte(Arrays.copyOfRange(header, 20, 24)); //プログラムの実行開始アドレス(headerの20byte～23byte(リトルエンディアン))
        int trSize    = get4byte(Arrays.copyOfRange(header, 24, 28)); //テキスト再配置情報のサイズ(headerの24byte～27byte(リトルエンディアン))
        int drSize    = get4byte(Arrays.copyOfRange(header, 28, 32)); //データ再配置情報のサイズ(headerの28byte～31byte(リトルエンディアン))

        //ヘッダ出力
        System.out.printf("magic  = %08x, text   = %08x, data   = %08x, bss    = %08x\n", magicNum, textSize, dataSize, bssSize);
        System.out.printf("syms   = %08x, entry  = %08x, trsize = %08x, drsize = %08x\n", symsSize, entryAddr, trSize, drSize);
        
        int textSizeMem = (textSize + 0x1ff) - ((textSize + 0x1ff) % 0x200); //メモリ上のtextセクションのサイズ
        int dataSizeMem = (dataSize + 0x1ff) - ((dataSize + 0x1ff) % 0x200); //メモリ上のdataセクションのサイズ

        memory = new Memory(textSizeMem+dataSizeMem); //メモリ

        //a.outのtextセグメントをメモリに格納する
        memory.loadToMemory(aout, headerSize, 0, textSize);
        //a.outのdataセグメントをメモリに格納する
        memory.loadToMemory(aout, headerSize + textSize, textSizeMem,dataSize);

        //textセクション出力
        System.out.print(".text\n");
        printBin(memory.getMemory(),0,textSize);
        //dataセクション出力
        System.out.print(".data\n");
        printBin(memory.getMemory(),textSizeMem,textSizeMem+dataSize);
    }

    /*
     * 4byteをリトルエンディアンで取得
     */
    public static int get4byte(byte[] b){
        return ByteBuffer.wrap(b).order(ByteOrder.LITTLE_ENDIAN).getInt();
    }

    /*
     * バイナリを出力する関数
     */
    public static void printBin(byte[] b,int start,int end){

        StringBuffer c = new StringBuffer(); //アスキー文字を格納する変数

        int i;
        for(i=start;i<end;i++) {
            //バイナリの位置（16進数表記）
            if(i%16 == 0) System.out.printf("%08x ",i);
            //バイナリの内容（16進数表記）
            System.out.printf("%02x ",b[i]);
            //制御文字の場合は"."、制御文字以外の場合はアスキー文字に変換した文字をセット
            if(b[i] < 33 || b[i] > 126){
                c.append(".");
            }else{
                c.append((char)b[i]);
            }

            //バイナリのそれぞれのbyteをアスキーコードに変換したもの
            if(i%16 == 15){
                printChar(c);
            }
        }

        //最終行が15byte以下の場合
        if(((i-1)%16) < 15){

            //表示位置を合わせるために空白で埋める
            for(;((i-1)%16)<15;i++){
                System.out.print("   ");
            }
            //バイナリのそれぞれのbyteをアスキーコードに変換したもの
            printChar(c);
        }
    }

    /*
     * バイナリのそれぞれのbyteをアスキーコードに変換したものを出力する関数
     */
    public static void printChar(StringBuffer c){
        System.out.print(c);
        System.out.print("\n");
        c.delete(0, c.length());
    }
}

class Memory{
    static byte[] memory;

    Memory(int size){
        memory = new byte[size];
    }

    void loadToMemory(byte[] src, int srcPos,int destPos, int length){
        System.arraycopy(src,srcPos,memory,destPos,length);
    }
    
    byte[] getMemory(){
    	return memory;
    }
}
```

## 逆アセンブラ

メモリにバイナリを読み込むことができたら、次に、textセクションの機械語をアセンブリ言語に翻訳してみましょう。

機械語はアセンブリ言語と1対1対応しているので、アセンブリ言語の命令は機械語の特定のバイナリのパターンに変換することができますし、その逆も可能です。

通常、逆アセンブラは機械語の仕様書を見ながらプログラムを書くことが多いのですが、ここでは、お手本になる逆アセンブラの結果から仕様を推測しながら作ってみます。
のちほど仕様書をもとにリファクタリングしますので、まずはバイナリの扱いとVAXの仕様に慣れることに注力してみてください。
手を動かしながら、機械語からアセンブリ言語への変換のルールに気づくことが大事です。

それでは、お手本となる逆アセンブラの結果を見てみましょう。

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

①0x0番地

* 00 00 ⇒ .word 0

これは、00 00と並んでいる場合に.word 0と変換しているようです。
.word 0はメモリの割り付けの表現なので、アセンブリ言語では0番地に1ワード分0を設定するという意味になっています。

②0x2番地と0xb番地

* d0 8f 00 02 00 00 5c ⇒ movl $0x200,ap
* d0 8f 10 02 00 00 5c ⇒ movl $0x210,ap

この2つの命令には法則性がありそうです。
2つを見比べてみると、d0 8fはmovlを示し、その次の4byteがオペランドの1つ目、5cがapを指しているように推測できます。

オペランドの1つ目を指していると思われる00 02 00 00と10 02 00 00はリトルエンディアンで、これをビッグエンディアンに書き直せば、それぞれ00 00 02 00、00 00 02 10となります。
これをアセンブリ言語で表すと、$0x200、$0x210となり、オペランドの1つ目と一致します。

③0x9番地と0x12番地

* bc 04 ⇒ chmk $4
* bc 01 ⇒ chmk $1

この2つの命令にも法則性が見えます。

どうやら、bcがchmkを表し、その次の1byteがオペランドを表しているように見えます。

実際の仕様は後で確認することとして、まずは、この解釈で逆アセンブラを書いてみましょう。

### 作ってみよう

以下に例を示します。

機械語をアセンブリ言語に翻訳する条件分岐は、if文ではなくswitch文で書いています。
これは、switch文で表すような分岐が多い条件は、javaのコンパイラが最適化してif文よりも高速に動作することが多いためです。

```java
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.file.Paths;
import java.util.Arrays;

public class Disasm {
	
	static Memory memory; //メモリ
	static int pc; //PC
	
	public static void main(String[] args){

        byte[] aout = null; //a.outを格納する変数

        //a.outからすべてのバイトを読み取り、byte配列に読み込む
        try {
            aout = java.nio.file.Files.readAllBytes(Paths.get(args[0]));
        } catch (IOException e) {
            e.printStackTrace();
        }

        int headerSize = 32; //headerのサイズ
        byte header[] = Arrays.copyOfRange(aout, 0,headerSize); //header(a.outの0byte～32byte)

        int magicNum  = get4byte(Arrays.copyOfRange(header, 0, 4)); //マジックナンバー(headerの0byte～6byte(リトルエンディアン))
        int textSize  = get4byte(Arrays.copyOfRange(header, 4, 8)); //textセクションのサイズ(headerの4byte～7byte(リトルエンディアン))
        int dataSize  = get4byte(Arrays.copyOfRange(header, 8, 12)); //dataセクションのサイズ(headerの8byte～11byte(リトルエンディアン))
        int bssSize   = get4byte(Arrays.copyOfRange(header, 12, 16)); //bssセクションのサイズ(headerの12byte～15byte(リトルエンディアン))
        int symsSize  = get4byte(Arrays.copyOfRange(header, 16, 20)); //シンボルテーブルのサイズ(headerの16byte～19byte(リトルエンディアン))
        int entryAddr = get4byte(Arrays.copyOfRange(header, 20, 24)); //プログラムの実行開始アドレス(headerの20byte～23byte(リトルエンディアン))
        int trSize    = get4byte(Arrays.copyOfRange(header, 24, 28)); //テキスト再配置情報のサイズ(headerの24byte～27byte(リトルエンディアン))
        int drSize    = get4byte(Arrays.copyOfRange(header, 28, 32)); //データ再配置情報のサイズ(headerの28byte～31byte(リトルエンディアン))

        //ヘッダ出力
        System.out.printf("magic  = %08x, text   = %08x, data   = %08x, bss    = %08x\n", magicNum, textSize, dataSize, bssSize);
        System.out.printf("syms   = %08x, entry  = %08x, trsize = %08x, drsize = %08x\n", symsSize, entryAddr, trSize, drSize);
        
        int textSizeMem = (textSize + 0x1ff) - ((textSize + 0x1ff) % 0x200); //メモリ上のtextセクションのサイズ
        int dataSizeMem = (dataSize + 0x1ff) - ((dataSize + 0x1ff) % 0x200); //メモリ上のdataセクションのサイズ

        memory = new Memory(textSizeMem+dataSizeMem); //メモリを初期化

        //a.outのtextセグメントをメモリに格納する
        memory.loadToMemory(aout, headerSize, 0, textSize);
        //a.outのdataセグメントをメモリに格納する
        memory.loadToMemory(aout, headerSize + textSize, textSizeMem,dataSize);

        pc = 0; //PCを初期化
        while(pc<textSize){
        	
        	//メモリアドレスを出力
        	System.out.printf("%08x: ", pc);
        	
        	//PCが指しているアドレスの値を取得してその内容によって分岐
        	switch(fetch()){
            case (byte)0x0:
            	
            	//PCが指しているアドレスの値を取得してその内容によって分岐
            	switch(fetch()){
            	case (byte)0x0:
            		System.out.print("               .word 0\n");
                	break;
            	}
                break;

            case (byte) 0xd0:
            	
            	//PCが指しているアドレスの値を取得してその内容によって分岐
            	switch(fetch()){
            	case (byte) 0x8f:
            		//PCが指しているアドレスの値をロング型のオペランドとして取得
            		int srcOprnd = get8byte(Arrays.copyOfRange(memory.getMemory(), pc, pc+4));
            		for(int i=0; i<4; i++) fetch();
            		
                	//PCが指しているアドレスの値を取得してその内容によって分岐
            		switch(fetch()){
            		case (byte) 0x5c:
            			System.out.printf("movl $0x%x,ap\n",srcOprnd);
            		}
                	break;
            	}
            	break;

            case (byte) 0xbc:
            	
            	//PCが指しているアドレスの値を取得してその内容によって分岐
            	switch(fetch()){
            	case (byte) 0x1:
               		System.out.printf("               chmk $0\n");
            		break;
            	case (byte) 0x4:
               		System.out.printf("               chmk $4\n");
                        break;
            	}
               	break;
            }
        }
    }

	/*
	 * メモリからフェッチ
	 */
    public static byte fetch(){
    	//PCが指しているアドレスから1byte取得
    	byte fetchByte = memory.getMemory()[pc];
    	//PCを1アドレス進める
    	pc++;
    	System.out.printf("%02x ", fetchByte);
    	return fetchByte;
    }
    
    /*
     * 4byteをリトルエンディアンで取得
     */
    public static int get4byte(byte[] b){
        return ByteBuffer.wrap(b).order(ByteOrder.LITTLE_ENDIAN).getInt();
    }

    /*
     * 8byteをリトルエンディアンで取得
     */
    public static int get8byte(byte[] b){
        return ByteBuffer.wrap(b).order(ByteOrder.LITTLE_ENDIAN).getInt();
    }
}

class Memory{
    static byte[] memory;

    Memory(int size){
        memory = new byte[size];
    }

    void loadToMemory(byte[] src, int srcPos,int destPos, int length){
        System.arraycopy(src,srcPos,memory,destPos,length);
    }
    
    byte[] getMemory(){
    	return memory;
    }
}
```

## バイナリの実行

最後に、バイナリを実行するプログラムを書いてみましょう。
これが、最初に作成する簡単な仮想マシンになります。
うまく動けば、コンソールに"hello"という文字列が表示されます。

まずは、CPUがバイナリをどのように解釈してコンソールに"hello"を出力しているのか見てましょう。

前章で説明したように、CPUは、最初にPCをメモリのアドレス0を指すように設定し、PCが指すアドレスにある命令をフェッチすると同時にPCを進め、フェッチした命令をデコードして実行します。
そして、PCがプログラムの最後まで到達すると実行を終わります。

ここから、PCが0に設定された後のCPUの動きを追うために、a.outの命令を1つずつ追いかけてみます。

CPUは機械語を解釈して実行しますが、人間には、機械語よりも機械語と1対1対応するアセンブリの方が意味が把握しやすいので、まずは、逆アセンブラの結果とメモリマップから、機械語とアセンブリで書いたソースとの対応を確認してみましょう。

### バイナリとアセンブリ

逆アセンブラ結果とメモリマップ、シンボル情報を再掲します。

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

```text
$ vaxmem a.out
magic = 00000108, text  = 00000014, data   = 00000020, bss    = 00000000
syms  = 00000000, entry = 00000000, trsize = 00000000, drsize = 00000000
.text
00000000  00 00 d0 8f 00 02 00 00  5c bc 04 d0 8f 10 02 00  ........\.......
00000010  00 5c bc 01                                       .\..
.data
00000200  03 00 00 00 01 00 00 00  18 02 00 00 06 00 00 00  ................
00000210  01 00 00 00 00 00 00 00  68 65 6c 6c 6f 0a 00 00  ........hello...
```

```text
$ vaxnm a.out
00000200 d args1
00000210 d args2
00000218 d hello
```

アセンブリのソースコードを再掲します。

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

まず、逆アセンブラ結果とアセンブリを見比べてみます。

textセクションを見てみると、まず、逆アセンブラのmovl $0x200, apとアセンブリのmovl $args1, apという差に気が付きます。

アセンブリのdataセクションを見ると、args1:というラベルがあります。
ラベルというのは、命令のアドレスを参照するために使用する英数字のことでした。
すなわち、args1:というラベルは、このラベルが指すアドレスを参照するための英数字です。
シンボル情報でargs1のアドレスを確認すると、具体的には、0x200を指していることがわかります。

よって、movl $args1, apは、args1をアドレスの0x200に変換すれば逆アセンブラのmovl $0x200, apになります。

同様に、逆アセンブラのmovl $0x210, apとアセンブリのmovl $args2, apも、シンボル情報からargs2がメモリアドレスの0x210にあることがわかるので、この2つの表記は書き方が異なるだけで対応していることがわかります。

このことを頭に入れて、ここからアセンブリを1行ずつ説明していきます。
アセンブリとバイナリは対応関係にあるので、メモリのどこに何が格納されていて、それがどのように参照されているのか確認しながら進めてください。

### .word 0

.word 0はメモリの割り付けの表現なので、アセンブリ言語では1ワード（2byte）分0を設定するという意味でした。
その通り、メモリの0番地には1ワード分の0が設定されています。

この1ワードは、**エントリマスク**と呼ばれるビット列です。
VAXでは、関数の先頭に必ずエントリマスクを設定することになっています。
エントリマスクについては○章で説明します。

### movl $0x200, ap

さて、ここから本格的に機械語を見ていくことになります。

movl命令の説明を再掲します。

* movl命令

movl命令は、設定元（一般的にソース・オペランドといいます。略して**src**と書かれることもあります）から設定先（一般的にデスティネーション・オペランドといいます。略して**dst**と書かれることもあります）に値をコピーする命令です。

movl命令の構文
```text
movl src, dst
```

movl $0x200, apを解釈してみましょう。

srcは$0x200という数値、dstはapというレジスタです。
今の段階では、レジスタは値を一時的に格納しておく変数のようなもの、と考えておけばよいでしょう。

すなわち、0x200という値をapに設定する、というのがmovl $0x200, apの意味です。 

### chmk $4

次に、chmk は割り込みを発生させる命令です。
割り込みには種類ごとに番号が決められていて、chmkの後にその番号が指定されます。

chmk $4は、割り込みの番号として4が指定されています。
これは、**write**システムコールを示す番号です。
writeシステムコールとは、指定された出力先にデータを出力するシステムコールです。

システムコールについては、○章で詳しく取り扱います。

ここでは、chmk $4が実行されると、writeシステムコールが呼び出され、OS（UNIX32/V）がレジスタapに設定されているメモリアドレスをもとに出力データを特定して指定された出力先にそのデータを出力する、と解釈してください。

出力文字列を特定する方法を詳しく見てみます。
レジスタapに設定されているのは0x200というメモリアドレスでした。
メモリマップで0x200を確認してみましょう。

```text
$ vaxmem a.out
magic = 00000108, text  = 00000014, data   = 00000020, bss    = 00000000
syms  = 00000000, entry = 00000000, trsize = 00000000, drsize = 00000000
.text
00000000  00 00 d0 8f 00 02 00 00  5c bc 04 d0 8f 10 02 00  ........\.......
00000010  00 5c bc 01                                       .\..
.data
00000200  03 00 00 00 01 00 00 00  18 02 00 00 06 00 00 00  ................
00000210  01 00 00 00 00 00 00 00  68 65 6c 6c 6f 0a 00 00  ........hello...
```

システムコールは、apに格納されているメモリアドレス（すなわちこのケースでは0x200番地）から、ロングワード単位でバイナリを解釈します。

* 引数の数：03 00 00 00

apに格納されているメモリアドレス（0x200番地）から1ロングワードが、システムコールで使う引数の数を表します。
0x200番地から1ロングワードを見ると03 00 00 00です。
これは、リトルエンディアンでメモリに格納されているため、解釈としては00 00 00 03となり、10進数で表せば3となります。
つまり、引数に3つのロングワードを取ることがわかるので、0x200番地から1ロングワード分進んだ0x204番地から3ロングワード分がシステムコールの引数であることを示しています。

* 出力先：01 00 00 00

0x204番地から1ロングワードは引数の1つ目である出力先（ファイルディスクリプタ）を表しています。
ファイルディスクリプタとは、OSが入出力に用いるファイルや標準入出力などを識別するために用いる識別子です。
0が標準入力、1が標準出力、2が標準エラー出力を表します。

リトルエンディアンで表されている01 00 00 00を解釈すると00 00 00 01となるので、10進数で表せば1となり、これは標準出力にデータを出力することをを表します。

* データの先頭アドレス：18 02 00 00

0x208番地から1ロングワードは引数の2つ目である、データが格納されているメモリの先頭のアドレスを表します。
リトルエンディアンで表されている18 02 00 00を解釈すると00 00 02 18となるので、メモリの先頭アドレスとして0x218番地を示していることがわかります。

メモリマップで0x218番地を確認してみましょう。

```text
$ vaxmem a.out
magic = 00000108, text  = 00000014, data   = 00000020, bss    = 00000000
syms  = 00000000, entry = 00000000, trsize = 00000000, drsize = 00000000
.text
00000000  00 00 d0 8f 00 02 00 00  5c bc 04 d0 8f 10 02 00  ........\.......
00000010  00 5c bc 01                                       .\..
.data
00000200  03 00 00 00 01 00 00 00  18 02 00 00 06 00 00 00  ................
00000210  01 00 00 00 00 00 00 00  68 65 6c 6c 6f 0a 00 00  ........hello...
```

0x218番地に格納されている値は0x68です。
また、バイナリをアスキー文字に変換したものを確認すると、0x68はhを表す数値であることが見て取れるでしょう。
アスキーコード表でも0x68がhを表すことを確認してみましょう。

同様に、0x219番地の0x65はe、0x21a番地と0x21b番地の0x6cはl、0x21d番地の0x6fはoを表していることが確認できます。
0x21e番地の0aは改行コードを表します。

どうやら'hello\n'という文字列が出力データのように思えます。

ただし、この引数は先頭のアドレスを示すだけで、その文字列がどこまで続いているかは指定されていません。
出力データは、'h'かもしれないし、'hell'かもしれません。
出力データがメモリのどこまで続いているのかは、3番目の引数で指定されます。

* 出力byte数：06 00 00 00

3番目の引数は、出力するbyte数です。
0x212番地から1ロングワードを見ると06 00 00 00です。
これは、リトルエンディアンでメモリに格納されているため、解釈としては00 00 00 06となり、10進数で表せば6となります。

出力byte数には6が指定されていることになるので、0x218番地から6byteが出力データとなります。
0x218番地から6byteは68 65 6c 6c 6f 0aなので、アスキー文字で表せば'hello\n'です。

つまり、apに0x218が設定されている状態で、chmk $4を実行するとOSによって、'hello\n'が標準出力に出力されることになります。

最後に、このメモリアドレスの関係をアセンブリとバイナリ、メモリマップの関連を見て確認してみましょう。

![movl $args1, ap](https://dl.dropboxusercontent.com/u/70189406/hikaku2_1.png)

### movl $0x210,ap

これは、movl $0x200,apを参考にして考えてみましょう。
movl $0x200,apは、0x200という値をapに設定する、という解釈をしました。

movl $0x210,apも同様に、0x210という値をapに設定する、と解釈できます。

### chmk, $0

chmk $0もchmk $4と同様に0を割り込みの番号として割り込みを発生させる命令です。

割り込みの番号0は、**exit**システムコールを示す番号です。
exitシステムコールとは、プロセスを終了するシステムコールです。

プロセスについては、○章で詳しく取り扱います。

chmk $0が実行されると、exitシステムコールが呼び出され、OS（UNIX32/V）がレジスタapに設定されているメモリアドレスをもとに終了ステータスを特定してプロセスを終了します。

apには0x210が設定されているので、その値を見てみましょう。

* 引数の数：01 00 00 00

apに格納されているメモリアドレス（0x210番地）から1ロングワードが、システムコールで使う引数の数を表します。
0x210番地から1ロングワードを見ると01 00 00 00です。
これは、リトルエンディアンでメモリに格納されているため、解釈としては00 00 00 01となり、10進数で表せば1となります。
つまり、引数に1つのロングワードを取ることがわかるので、0x210番地から1ロングワード分進んだ0x214番地から1ロングワード分がシステムコールの引数であることを示しています。

* 終了ステータス：00 00 00 00

0x214番地から1ロングワードは引数の終了ステータスを表しています。
終了ステータスとは、プロセスがどのような状態で終わったのかを表すものです。
一般的に、0は正常終了、0以外が異常終了を表します。

今回は、0が引数として設定されているので、正常終了でプロセスを終了することになります。

### 作ってみよう

それでは、先ほど作成した逆アセンブラと、上で見てきた解釈をもとにa.outを実行する仮想マシンを作ってみましょう。

```java
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.file.Paths;
import java.util.Arrays;

public class VirtualMachine {
	
	static Memory memory; //メモリ
	static int pc; //PC
	
	public static void main(String[] args){

        byte[] aout = null; //a.outを格納する変数

        //a.outからすべてのバイトを読み取り、byte配列に読み込む
        try {
            aout = java.nio.file.Files.readAllBytes(Paths.get(args[0]));
        } catch (IOException e) {
            e.printStackTrace();
        }

        int headerSize = 32; //headerのサイズ
        byte header[] = Arrays.copyOfRange(aout, 0,headerSize); //header(a.outの0byte～32byte)

        int magicNum  = get4byte(Arrays.copyOfRange(header, 0, 4)); //マジックナンバー(headerの0byte～6byte(リトルエンディアン))
        int textSize  = get4byte(Arrays.copyOfRange(header, 4, 8)); //textセクションのサイズ(headerの4byte～7byte(リトルエンディアン))
        int dataSize  = get4byte(Arrays.copyOfRange(header, 8, 12)); //dataセクションのサイズ(headerの8byte～11byte(リトルエンディアン))
        int bssSize   = get4byte(Arrays.copyOfRange(header, 12, 16)); //bssセクションのサイズ(headerの12byte～15byte(リトルエンディアン))
        int symsSize  = get4byte(Arrays.copyOfRange(header, 16, 20)); //シンボルテーブルのサイズ(headerの16byte～19byte(リトルエンディアン))
        int entryAddr = get4byte(Arrays.copyOfRange(header, 20, 24)); //プログラムの実行開始アドレス(headerの20byte～23byte(リトルエンディアン))
        int trSize    = get4byte(Arrays.copyOfRange(header, 24, 28)); //テキスト再配置情報のサイズ(headerの24byte～27byte(リトルエンディアン))
        int drSize    = get4byte(Arrays.copyOfRange(header, 28, 32)); //データ再配置情報のサイズ(headerの28byte～31byte(リトルエンディアン))

        int textSizeMem = (textSize + 0x1ff) - ((textSize + 0x1ff) % 0x200); //メモリ上のtextセクションのサイズ
        int dataSizeMem = (dataSize + 0x1ff) - ((dataSize + 0x1ff) % 0x200); //メモリ上のdataセクションのサイズ

        memory = new Memory(textSizeMem+dataSizeMem); //メモリを初期化

        //a.outのtextセグメントをメモリに格納する
        memory.loadToMemory(aout, headerSize, 0, textSize);
        //a.outのdataセグメントをメモリに格納する
        memory.loadToMemory(aout, headerSize + textSize, textSizeMem,dataSize);

        pc = 0; //PCを初期化
        int ap = 0; //APを初期化
        while(pc<textSize){
        	
        	//PCが指しているアドレスの値を取得してその内容によって分岐
        	switch(fetch()){
            case (byte)0x0:
            	
            	//PCが指しているアドレスの値を取得してその内容によって分岐
            	switch(fetch()){
            	case (byte)0x0:
            		//特に処理をしない
                	break;
            	}
                break;

            case (byte) 0xd0:
            	
            	//PCが指しているアドレスの値を取得してその内容によって分岐
            	switch(fetch()){
            	case (byte) 0x8f:
            		//PCが指しているアドレスの値をロング型のオペランドとして取得
            		int srcOprnd = get8byte(Arrays.copyOfRange(memory.getMemory(), pc, pc+4));
            		for(int i=0; i<4; i++) fetch();
            		
                	//PCが指しているアドレスの値を取得してその内容によって分岐
            		switch(fetch()){
            		case (byte) 0x5c:
                		ap = srcOprnd;
                   	    break;
            		}
                	break;
            	}
            	break;

            case (byte) 0xbc:
            	
            	//PCが指しているアドレスの値を取得してその内容によって分岐
            	switch(fetch()){
            	case (byte) 0x0:
            		System.exit(get8byte(Arrays.copyOfRange(memory.getMemory(), ap+4, ap+8)));
            		break;
            	case (byte) 0x4:
            		StringBuffer c = new StringBuffer(); //アスキー文字を格納する変数
            	    int fd = get8byte(Arrays.copyOfRange(memory.getMemory(), ap+4, ap+8));
            	    int address = get8byte(Arrays.copyOfRange(memory.getMemory(), ap+8, ap+12));
            	    int length = get8byte(Arrays.copyOfRange(memory.getMemory(), ap+12, ap+16));
            	    
            	    for(int j=0;j<length;j++){
                   	    c.append((char)memory.getMemory()[address + j]);
            	    }
            	    
            	    switch(fd){
            	    case 1:
                		System.out.print(c);
            	    	break;
            	    }
            		break;
            	};
               	break;
            }
        }
    }

	/*
	 * メモリからフェッチ
	 */
    public static byte fetch(){
    	//PCが指しているアドレスから1byte取得
    	byte fetchByte = memory.getMemory()[pc];
    	//PCを1アドレス進める
    	pc++;
    	return fetchByte;
    }
    
    /*
     * 4byteをリトルエンディアンで取得
     */
    public static int get4byte(byte[] b){
        return ByteBuffer.wrap(b).order(ByteOrder.LITTLE_ENDIAN).getInt();
    }

    /*
     * 8byteをリトルエンディアンで取得
     */
    public static int get8byte(byte[] b){
        return ByteBuffer.wrap(b).order(ByteOrder.LITTLE_ENDIAN).getInt();
    }
}
class Memory{
    static byte[] memory;

    Memory(int size){
        memory = new byte[size];
    }

    void loadToMemory(byte[] src, int srcPos,int destPos, int length){
        System.arraycopy(src,srcPos,memory,destPos,length);
    }
    
    byte[] getMemory(){
    	return memory;
    }
}
```
