# VAXの基礎知識

これから、VAXのインタプリタを作ります。
そのために必要なVAXの基礎知識を説明します。

## レジスタ

VAXは、アドレスやデータを一時的に記憶数rための16個の汎用レジスタを持っています。
個々のレジスタはRn（nは0～15の整数）であらわします。

特定のレジスタには特定の使い方と特殊な名前がつけられています。

### 専用レジスタ

R15はPC（プログラム・カウンタ）です。

R14はSP（スタック・ポインタ）です。

R13はFP（フレーム・ポインタ）です。

R12はAP（引数ポインタ）です。

### 汎用レジスタ

R2～R11は特別な意味を持たない汎用レジスタです。プログラムで自由に使うことができます。

R1は関数の結果を返すために使用されます。

R0は関数の結果やサービスのステータスを表すために使用されます。

### ステータスレジスタ

VAXでは、演算の状態をステータスレジスタで管理しています。

## 仮想メモリ

VAXの物理メモリと仮想メモリの話を書く。


## アセンブリ言語

アセンブリ言語とは…

### 記法

* AT&T記法
* Intel記法

アセンブリ言語は、オペコードとオペランドからなります。
VAXのアセンブリ言語も一般の場合と同様に、以下のような構文であらわされます。

```text
オペコード オペランド1, オペランド2, …, オペランドn
```

オペコードには、命令セットの中の命令を1つ指定します。
オペランドは、命令が参照するデータ（およびその指定方法）を指定します。

### 命令セット

### コメント

### セクション

### ラベル

### データ形式

### 式

### アドレッシングモード

### REPL

ここでは、アセンブリ言語の動作を確認できるプログラム（REPL）を使って、VAXのアセンブリ語に慣れてみましょう。

* movl命令

movl命令は、移動元（source operand）から移動先（destination operand）に値をコピーする命令です。

movl source,destinationと書きます。
実際に動かして確認してみましょう。

まず、REPLを起動します。

```text
$ vaxrepl
Press [Ctrl]+[C] to exit.

r0 = 00000000  r1 = 00000000  r2 = 00000000  r3 = 00000000
r4 = 00000000  r5 = 00000000  r6 = 00000000  r7 = 00000000
r8 = 00000000  r9 = 00000000  r10= 00000000  r11= 00000000
ap = 00000000  fp = 00000000  sp = 0003fffc  pc = 00000000 ----

VAX>
```

簡単なmovl命令を動かしてみます。

まず、汎用レジスタR2に"1"という値を設定してみます。

```text
VAX> movl $1, r2
00000000  d0 01 52  movl $1,r2
r0 = 00000000  r1 = 00000000  r2 = 00000001  r3 = 00000000
r4 = 00000000  r5 = 00000000  r6 = 00000000  r7 = 00000000
r8 = 00000000  r9 = 00000000  r10= 00000000  r11= 00000000
ap = 00000000  fp = 00000000  sp = 0003fffc  pc = 00000003 ----
```

R2に1が設定されていることが確認できたでしょうか。

* $n（nは数値）を指定することで、数値そのものを指定することができます。
* rn（nは0～15）を指定することで、汎用レジスタを指定することができます。

次に、R2の内容をR3にコピーしてみましょう。

```text
VAX> movl r2, r3
00000003  d0 52 53  movl r2,r3
r0 = 00000000  r1 = 00000000  r2 = 00000001  r3 = 00000001
r4 = 00000000  r5 = 00000000  r6 = 00000000  r7 = 00000000
r8 = 00000000  r9 = 00000000  r10= 00000000  r11= 00000000
ap = 00000000  fp = 00000000  sp = 0003fffc  pc = 00000006 ----
```

ステータスレジスタについても確認してみましょう。
このREPLでは、ステータスレジスタのNZVCを確認できます。

```text
VAX> movl $0, r3
00000009  d0 00 53  movl $0,r3
r0 = 00000000  r1 = 00000000  r2 = 00000001  r3 = 00000000
r4 = 00000000  r5 = 00000000  r6 = 00000000  r7 = 00000000
r8 = 00000000  r9 = 00000000  r10= 00000000  r11= 00000000
ap = 00000000  fp = 00000000  sp = 0003fffc  pc = 0000000c -Z--
```

R3に"0"が設定され、Zが表示されたことが確認できたでしょうか。
movlでは、設定元（ソースオペランド）の値が0だった場合に、Z(ZEROフラグ)が設定されます。

NVCについても、同じように確認できます。

今後、VAXのアセンブラの動きを確認したい場合は、REPLを用いて試してみてください。

## バイナリのフォーマット

VAX（のOS）は、プログラムを以下のようにメモリ上に展開します。

![メモリマップ](https://dl.dropboxusercontent.com/u/70189406/bin-mem.png)

セグメントの領域は必ず0x200の単位で確保されます。
この例だとtextセグメントのサイズは0x14ですが、メモリ上では0x200のサイズの領域が確保されています。

**【修正】パディングの抽象的な説明を先に入れ、↑の具体例を出す(n)**

以下にVAXのメモリマップのjavaでの実装例を示します。

javaでの実装例
```java
public class FileDump {
    public static void main(String[] args){
    	/*
    	 * a.outのファイルの構成
    	 */
    	//a.out
    	byte[] aout = null;
    	
    	//a.outからすべてのバイトを読み取り、byte配列に読み込む
    	try {
			aout = java.nio.file.Files.readAllBytes((new File("a.out")).toPath());
		} catch (IOException e) {
			System.exit(0);
		}
        
    	//headerのサイズ
    	int headerSize = 32;
    	//header(a.outの0byte～32byte)
    	byte header[] = Arrays.copyOfRange(aout,0,headerSize);
    	
    	//textセグメントのサイズ(headerの4byte～7byte(リトルエンディアン))
    	int textSize = header[7] << 12 | header[6] << 8 | header[5] << 4 | header[4];
    	//dataセグメントのサイズ(headerの8byte～11byte(リトルエンディアン))
    	int dataSize = header[11] << 12 | header[10] << 8 | header[9] << 4 | header[8];
    	
    	//textセグメント(a.outの33byte+textセグメントのサイズ)
    	byte text[] = Arrays.copyOfRange(aout,headerSize,headerSize+textSize);
    	//dataセグメント
    	byte data[] = Arrays.copyOfRange(aout,headerSize+textSize,headerSize+textSize+dataSize);
    	
    	//出力
    	print(header);
    	print(text);
    	print(data);
    	
    	/*
    	 * a.outのメモリ配置
    	 */
    	//メモリ上のtextセグメントのサイズ
    	int textSizeMem = (textSize + 0x1ff) - ((textSize + 0x1ff) % 0x200);
    	//メモリ上のdataセグメントのサイズ
    	int dataSizeMem = (dataSize + 0x1ff) - ((dataSize + 0x1ff) % 0x200);
    	
    	//メモリ
    	byte mem[] = new byte[textSizeMem + dataSizeMem];
    	//a.outのtextセグメントをメモリに格納する
    	System.arraycopy(text,0,mem,0,text.length);
    	//a.outのdataセグメントをメモリに格納する
    	System.arraycopy(data,0,mem,textSizeMem,data.length);

    	//出力
    	print(mem);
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
```

**【修正】CopyOfRange、arraycopyの説明を追加する(n)**

## システムコール

システムコールとは…。

