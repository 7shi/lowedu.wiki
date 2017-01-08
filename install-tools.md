## msys2のインストールと設定手順

本書ではvaxrunというツールを使用してVAXの動きを確認しますが、
vaxrunを用意する前に、まずmsys2をインストールします。
msys2とはwindows上で使えるunix風環境です。

msys2をインストールするには、下記公式サイトにアクセスしてください。

https://msys2.github.io/

こちらのサイトに32bit版、64bit版のインストーラのexeがありますので、
ダウンロードしてこのサイトに記載されている手順通りにインストールを行います。
このサイトは英語ですが、インストール手順は1ステップごとに画像やコマンドが
記載されているため、そちらに従って手順を進めればインストールできます。


msys2を快適に使用するために、下記の設定を行うことをお勧めします。

### Windowsコマンドの文字化けや起動時に固まるのを防ぐ
Windowsネイティブのコマンドが文字化けしたり、msys2起動時に固まったりする問題を
回避するため、下記のコマンドでwinptyというパッケージをインストールします。

`
$ pacman -S base-devel gcc nasm yasm python tar zip winpty
`

### ショートカットを設定する
msys2をインストールすると、スタートメニューにいくつかショートカットが登録されます。

1. MinGW-w64 Win32 Shell
2. MinGW-w64 Win64 Shell
3. MSYS2 Shell

1と2はMSYS2に依存しないWindowsネイティブのバイナリを扱うモードで、
本書が対象とするUNIX v6を扱うには不向きです。
そのため3のショートカットを右クリックしてスタート画面にピン止めしたり、
タスクバーに表示しておくと便利でしょう。
タスクバーには下図の左側のアイコンが追加されます。
このアイコンをクリックすると、ウィンドウは別に表示されます。


### フォントを読みやすいものに変える
msys2標準のフォントのままだと日本語がつぶれて読みにくいのて、
下記のフォントに変更することをお勧めします。

#### Ricty Diminished
こちらはプログラミングようにデザインされたフォントです。
下記コマンドを実行し、フォントをダウンロードしてフォルダを開いてください。

`
$ mkdir ricty
$ cd ricty
$ wget http://www.rs.tus.ac.jp/yyusa/ricty_diminished/ricty_diminished-4.0.1.tar.gz
$ tar xvf ricty_diminished-4.0.1.tar.gz
$ start .
`

配布物には複数のフォントがありますが、以下に示すどちらかだけをインストールすれば良いでしょう。Discordの方は7やZなどに特徴があります。

・RictyDiminished-Regular.ttf
・RictyDiminishedDiscord-Regular.ttf

#### フォントを設定する
次に、msys2を起動してmsys2のウィンドウ内で右クリックし、
Optionosを開いてください。
Looksの下記設定を変更すると見やすくなります
・Foregroundを白にする
　（デフォルトの灰色よりコントラストがはっきりします）
・TransparencyをMedにする
　（ウィンドウが半透明になり、ウィンドウの背後が見えるようになります。

Textの下記設定でフォントに関する変更を行います。
・Font: Ricty Diminished (またはDiscord), 11-point（または12-point）
・Font smoothing: Partial（設定しないと字が欠けます）
・Locale: ja_JP
・Character set: UTF-8

設定後、OKボタンをクリックすると変更が反映されます。

～続きを書く～


## vaxrunのインストール手順

第4章でVAX仮想マシンを作成する際に使用する「vaxrun」というツールのインストール手順を説明します。

まず、「msys2のインストール手順」でインストールしたmsys2を起動してください。

vaxrunをインストールしたいディレクトリに移動してください。

`
cd lowEducation/vax (例)
`

Mercurialというソースコード管理システムからvaxrunを自分のPCにダウンロードします。

$ hg clone https://bitbucket.org/7shi/vaxrun

ダウンロードしたフォルダに移動します。

`
$ cd vaxrun
`

makeという、ダウンロードしたvaxrunを使用できるように〇〇〇するコマンドを実行します。

`
$ make install-msys2
$ make
$ make install
`

これでvaxrunを使用することができます。
試しに下記のC言語のhello.cというテキストファイルを作成し、vaxrunで実行してみましょう。
※この作業は第4章でも同じことを行います。第4章ではC言語やvaxrunの各コマンドについても
　より詳しく説明してありますので、これ以降は第4章を進める時に確認してもよいです。

hello.c

`
main() {
    printf("hello\n");
    return 0;
}
`

hello.cを、適当なディレクトリを作成し、配置します。
msys2でhello.cが存在するディレクトリに移動します。
vaxrunの「vaxcc」というコマンドでコンパイルします。

`
$ cd test
$ vaxcc hello.c
`

コンパイルしたファイルがa.outというファイル名で作成されますので、
vaxrunの「vaxrun」というバイナリファイルを実行するコマンドでa.outを実行します。

`
$ vaxrun a.out
hello
`

vaxrunの実行後にhello.cで出力させている「hello」の文字が表示されれば、
vaxrunは正しく動作していることを確認できます。
