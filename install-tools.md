vaxrunを使用するにはJDKが必要です。JavaSE8以降のバージョンのJDKをダウンロードしてください。

また、Windowsの方は[付録A. MSYS2のインストールと設定](msys2)を参照して、以降の手順を進める前にMSYS2をインストールしてください。

## vaxrunのインストール手順

第4章でVAX仮想マシンを作成する際に使用する「vaxrun」というツールのインストール手順を説明します。

まず、「msys2のインストール手順」でインストールしたmsys2を起動してください。

vaxrunをインストールしたいディレクトリに移動してください。

```text
cd lowEducation/vax (例)
```

Mercurialというソースコード管理システムからvaxrunを自分のPCにダウンロードします。

!!! Mercurialは本で提供するZIPに内包される予定 !!!

```text
$ hg clone https://bitbucket.org/7shi/vaxrun
```

ダウンロードしたフォルダに移動します。

```text
$ cd vaxrun
```

ダウンロードしたvaxrunを使用できるように以下のコマンドを実行します。

```text
$ make install-msys2
$ make
$ make install
```

これでvaxrunを使用することができます。
試しに下記のC言語のhello.cというテキストファイルを作成し、vaxrunで実行してみましょう。
※この作業は第4章でも同じことを行います。第4章ではC言語やvaxrunの各コマンドについても
　より詳しく説明してありますので、これ以降は第4章を進める時に確認してもよいです。

hello.c

```c
main() {
    printf("hello\n");
    return 0;
}
```

hello.cを、適当なディレクトリを作成し、配置します。
msys2でhello.cが存在するディレクトリに移動します。
vaxrunの「vaxcc」というコマンドでコンパイルします。

```text
$ cd test
$ vaxcc hello.c
```

コンパイルしたファイルがa.outというファイル名で作成されますので、
vaxrunの「vaxrun」というバイナリファイルを実行するコマンドでa.outを実行します。

```text
$ vaxrun a.out
hello
```

vaxrunの実行後にhello.cで出力させている「hello」の文字が表示されれば、
vaxrunは正しく動作していることを確認できます。
