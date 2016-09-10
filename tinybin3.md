# 少しずつ実行できるバイナリを増やしてみよう

前章で、文字列を出力するバイナリが実行できる仮想マシンが完成しました。
ここから、簡単な仮想マシンを少しずつ拡張して、徐々に色々なバイナリを実行できるようにしていきましょう。

## メモリを操作するバイナリ

メモリを操作して出力する文字列を変更するバイナリの実行に挑戦します。

まず、アセンブリをアセンブルしてバイナリを作ります。

write-1.s
```text
#-----------------------------
# text セクション
#-----------------------------
.text

# エントリマスク
.word 0

# r1 = hello;
# *(uint32_t *)r1 = 'H'|'E'<<8|'L'<<16|'L'<<24;
movl $hello, r1
movl $'H|'E<8|'L<16|'L<24, (r1)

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

まず、実行結果を確認するために、アセンブルして実行してみましょう。

```text
$ vaxas write-1.s
$ vaxrun a.out
HELLo
```

先ほどの'hello'と比べるみると、先頭4文字が大文字に置き換わっているのがわかります。

これから、逆アセンブルの結果、バイナリダンプ、メモリマップを使って、どのような仕組みで先頭4文字が置き換わっているのか見ていきましょう。

```text
$ vaxdis a.out
magic = 00000108, text  = 00000024, data   = 00000020, bss    = 00000000
syms  = 00000000, entry = 00000000, trsize = 00000000, drsize = 00000000
00000000: 00 00                    .word 0
00000002: d0 8f 18 02 00 00 51     movl $0x218,r1
00000009: d0 8f 48 45 4c 4c 61     movl $0x4c4c4548,(r1)
00000010: d0 8f 00 02 00 00 5c     movl $0x200,ap
00000017: bc 04                    chmk $4
00000019: d0 8f 10 02 00 00 5c     movl $0x210,ap
00000020: bc 01                    chmk $1
00000022: 00                       halt
00000023: 00                       halt
```

```text
.text
00000000  00 00 d0 8f 18 02 00 00  51 d0 8f 48 45 4c 4c 61
00000010  d0 8f 00 02 00 00 5c bc  04 d0 8f 10 02 00 00 5c
00000020  bc 01 00 00                                      
.data
00000200  03 00 00 00 01 00 00 00  18 02 00 00 06 00 00 00
00000210  01 00 00 00 00 00 00 00  68 65 6c 6c 6f 0a 00 00
```

### movl $0x218,r1

0x218をr1に格納します。

### movl $0x4c4c4548,(r1)

r1には、0x218という値が格納されていました。
(r1)というようにレジスタに()を付けると、0x218番地の具体的な中身を指す表現になります。
また、movlはロングワード型をオペランドの対象にする命令なので、0x218番地から1ロングワード分である0x218番地から0x21b番地までがdstオペランドの対象になります。
このmovl命令は、0x218番地から0x21b番地の中身に0x4c4c4548をコピーする、という解釈をします。
オペランドはリトルエンディアンなので、実際には、0x218番地の68(=h)を48(H)、0x219番地の65(=e)を45(E)、0x21a番地の6c(=l)を4c(=L)、0x21b番地の6c(=l)を4c(=L)で上書きします。

参考に、実行前のメモリマップと実行後のメモリマップを載せます。

movl $0x4c4c4548,(r1)実行前
```text
.text
00000000  00 00 d0 8f 18 02 00 00  51 d0 8f 48 45 4c 4c 61
00000010  d0 8f 00 02 00 00 5c bc  04 d0 8f 10 02 00 00 5c
00000020  bc 01 00 00                                      
.data
00000200  03 00 00 00 01 00 00 00  18 02 00 00 06 00 00 00
00000210  01 00 00 00 00 00 00 00  68 65 6c 6c 6f 0a 00 00
```

movl $0x4c4c4548,(r1)実行後
```text
.text
00000000  00 00 d0 8f 18 02 00 00  51 d0 8f 48 45 4c 4c 61
00000010  d0 8f 00 02 00 00 5c bc  04 d0 8f 10 02 00 00 5c
00000020  bc 01 00 00                                      
.data
00000200  03 00 00 00 01 00 00 00  18 02 00 00 06 00 00 00
00000210  01 00 00 00 00 00 00 00  48 45 4c 4c 6f 0a 00 00
```

その後のバイナリは前章と同じですので、movl $0x4c4c4548,(r1)で大文字に置き換わったデータが標準出力に出力されることになります。

### 仮想マシンを拡張しよう

まず、逆アセンブラを拡張してみましょう。

注意する点は以下の通りです。

* エントリマスク

エントリマスクは関数の先頭のみなので、関数の先頭以外で00が指定されている場合、エントリマスクではなくhalt（CPUの実行を止める命令）とします。
本来はここに命令はないのですが、textセクションは32bit（4byte）単位で作られるため、最後の命令の後にtextセクションのサイズ調整のために2byte分の00 00というバイナリがtextセクションの命令として存在することになっています。
そこで、その調整部分については00(=halt命令)を実行することで、CPUの実行を止め、命令がなかったものと同等の動きとしているのです。

* movl命令

先頭の3つのmovl命令を見比べてみます。

```text
00000002: d0 8f 18 02 00 00 51     movl $0x218,r1
00000009: d0 8f 48 45 4c 4c 61     movl $0x4c4c4548,(r1)
00000010: d0 8f 00 02 00 00 5c     movl $0x200,ap
```

これらを見てみると、はじめのd0 8fは共通で、その後の4byteがリトルエンディアンでsrcオペランドを表し、最後の1byteがdstオペランドを表しているように思えます。
ここでは、dstオペランドは、51の時にr1、61の時に(r1)、5cの時にapを表しているとして逆アセンブラを書いてみましょう。
詳しい仕様は後ほど取り上げます。

拡張部分のサンプル
```java
        while(pc<textSize){
        	
        	//メモリアドレスを出力
        	System.out.printf("%08x: ", pc);
        	
        	//PCが指しているアドレスの値を取得してその内容によって分岐
        	switch(fetch()){
            case (byte)0x0:
            	
            	//関数の先頭でない場合はエントリマスクではなくhalt
            	if(pc>1){
            		System.out.print("                  halt\n");
                	break;
            	}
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
            		case (byte) 0x51:
            			System.out.printf("movl $0x%x,r1\n",srcOprnd);
            		    break;
            		case (byte) 0x5c:
            			System.out.printf("movl $0x%x,ap\n",srcOprnd);
            		    break;
            		case (byte) 0x61:
            			System.out.printf("movl $0x%x,(r1)\n",srcOprnd);
        		        break;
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
```

次に、仮想マシンを拡張します。

拡張部分のサンプル
```java
        int ap = 0; //APを初期化
        int r1 = 0; //R1を初期化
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
           		    case (byte) 0x51:
            		    r1 = srcOprnd;
        		        break;
        	 	    case (byte) 0x5c:
            		    ap = srcOprnd;
           	            break;
        		    case (byte) 0x61:
        		    	memory.getMemory()[r1] = (byte) (srcOprnd << 24 >> 24);
      		    	    memory.getMemory()[r1+1] = (byte) (srcOprnd << 16 >> 24);
      		    	    memory.getMemory()[r1+2] = (byte) (srcOprnd << 8 >> 24);
      		    	    memory.getMemory()[r1+3] = (byte) (srcOprnd >> 24);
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
```

## ディスプレースメント

相対アドレス指定によるメモリ操作を行います。

### アセンブリ言語のソースコードを修正してバイナリコードを作ろう

write-1.s
```text
#-----------------------------
# text セクション
#-----------------------------
.text

# エントリマスク
.word 0

# r1 = hello;
# *(uint32_t *)(r1 + 1) = 'E'|'L'<<8|'L'<<16|'O'<<24;
movl $hello, r1
movl $'E|'L<8|'L<16|'O<24, 1(r1)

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

このアセンブリ言語のソースコードをアセンブルし、実行すると以下の結果が得られます。

```text
$ vaxas write-2.s
$ vaxrun a.out
hELLO
```

後ろ4文字が大文字に置き換わっているのがわかります。
これから、逆アセンブルの結果、バイナリダンプ、メモリダンプを使って、どのような仕組みで後ろ4文字が置き換わっているのか見ていきましょう。

### バイナリコードを分析しよう

```text
$ vaxdis a.out
magic = 00000108, text  = 00000024, data   = 00000020, bss    = 00000000
syms  = 00000030, entry = 00000000, trsize = 00000018, drsize = 00000008
00000000: 00 00                    .word 0
00000002: d0 8f 18 02 00 00 51     movl $0x218,r1
00000009: d0 8f 45 4c 4c 4f a1 01  movl $0x4f4c4c45,1(r1)
00000011: d0 8f 00 02 00 00 5c     movl $0x200,ap
00000018: bc 04                    chmk $4
0000001a: d0 8f 10 02 00 00 5c     movl $0x210,ap
00000021: bc 01                    chmk $1
00000023: 00                       halt
```

```text
$ hexdump -C a.out
00000000  08 01 00 00 24 00 00 00  20 00 00 00 00 00 00 00  |....$... .......|
00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000020  00 00 d0 8f 18 02 00 00  51 d0 8f 45 4c 4c 4f a1  |........Q..ELLO.|
00000030  01 d0 8f 00 02 00 00 5c  bc 04 d0 8f 10 02 00 00  |.......\........|
00000040  5c bc 01 00 03 00 00 00  01 00 00 00 18 02 00 00  |\...............|
00000050  06 00 00 00 01 00 00 00  00 00 00 00 68 65 6c 6c  |............hell|
00000060  6f 0a 00 00                                       |o...|
00000064
```

```text
.text
00000000  00 00 d0 8f 18 02 00 00  51 d0 8f 45 4c 4c 4f a1 
00000010  01 d0 8f 00 02 00 00 5c  bc 04 d0 8f 10 02 00 00
00000020  5c bc 01 00                                      
.data
00000200  03 00 00 00 01 00 00 00  18 02 00 00 06 00 00 00
00000210  01 00 00 00 00 00 00 00  68 65 6c 6c 6f 0a 00 00
```

### movl $'E|'L<8|'L<16|'O<24, 1(r1)

$helloは"hello"という文字列が格納されているアドレスを指すラベルです。
具体的には、メモリのアドレス0x218を指しています。
つまり、このmovl命令では、0x218をr1に格納しています。