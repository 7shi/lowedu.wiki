## 付録A. MSYS2のインストールと設定

本書ではvaxrunというツールを使用してVAXの動きを確認しますが、
vaxrunを用意する前に、まずMSYS2をインストールします。

MSYS2とはWindows上で使えるUNIX風環境です。

※ MicrosoftからBash on Ubuntu on Windowsが提供されていますが、執筆時点ではJavaが安定して動かないことと、Windows 10でしか利用できないことから、本書ではMSYS2で説明します。

MSYS2をインストールするには、下記公式サイトにアクセスしてください。

https://msys2.github.io/

こちらのサイトに32bit版、64bit版のインストーラのexeがありますので、
ダウンロードしてこのサイトに記載されている手順通りにインストールを行います。
このサイトは英語ですが、インストール手順は1ステップごとに画像やコマンドが
記載されているため、そちらに従って手順を進めればインストールできます。
手順5でコマンドを実行すると、画面を閉じるようメッセージが表示されることがあります。
その場合は一度画面を閉じ、手順6、手順7を実行してください。


MSYS2を快適に使用するために、下記の設定を行うことをお勧めします。

### Windowsコマンドの文字化けや起動時に固まるのを防ぐ

Windowsネイティブのコマンドが文字化けしたり、MSYS2起動時に固まったりする問題を
回避するため、下記のコマンドでwinptyというパッケージをインストールします。

```text
$ pacman -S base-devel gcc nasm yasm python tar zip winpty vim
```
上記のコマンドを実行後、表示されるメッセージに従ってインストールを進めてください。

### ショートカットを設定する

msys2をインストールすると、スタートメニューにいくつかショートカットが登録されます。

1. MinGW-w64 Win32 Shell
2. MinGW-w64 Win64 Shell
3. MSYS2 Shell

1と2はMSYS2に依存しないWindowsネイティブのバイナリを扱うモードで、
本書が対象とするUNIX v6を扱うには不向きです。
そのため3のショートカットを右クリックしてスタート画面登録しておくと便利でしょう。


### フォントを読みやすいものに変える

msys2標準のフォントのままだと日本語がつぶれて読みにくいのて、
下記のフォントに変更することをお勧めします。

#### Ricty Diminished

こちらはプログラミングようにデザインされたフォントです。
下記コマンドを実行し、フォントをダウンロードしてフォルダを開いてください。

```text
$ mkdir ricty
$ cd ricty
$ wget http://www.rs.tus.ac.jp/yyusa/ricty_diminished/ricty_diminished-4.0.1.tar.gz
$ tar xvf ricty_diminished-4.0.1.tar.gz
$ start .
```

配布物には複数のフォントがありますが、以下に示すどちらかだけをインストールすれば良いでしょう。Discordの方は7やZなどに特徴があります。
インストールはインストールしたいフォントのファイルの右クリックメニューから「インストール」を選択することで可能です。

* RictyDiminished-Regular.ttf
* RictyDiminishedDiscord-Regular.ttf

#### フォントを設定する

次に、msys2を起動してmsys2のウィンドウ内で右クリックし、
Optionosを開いてください。
Looksの下記設定を変更すると見やすくなります

* Foregroundを白にする
　（デフォルトの灰色よりコントラストがはっきりします）
* TransparencyをMedにする
　（ウィンドウが半透明になり、ウィンドウの背後が見えるようになります。

Textの下記設定でフォントに関する変更を行います。

* Font: Ricty Diminished (またはDiscord), 11-point（または12-point）
* Font smoothing: Partial（設定しないと字が欠けます）
* Locale: ja_JP
* Character set: UTF-8

設定後、[Save]ボタンをクリックすると変更が反映されます。

#### シェルの設定

msysをインストールしたディレクトリ内のhome\Mainフォルダに存在する.bashrcファイルを好きなエディタで次のように修正してください。

※ 行頭の@@が行番号、+が追加、-が削除という意味です。-の後に同数の+が続く場合は、行に変更を加えていると解釈します。

```text
@@ -14,6 +14,8 @@
 # a patch to the msys2 mailing list.
 
 # User dependent .bashrc file
+alias vi=vim
+alias hd='hexdump -C'
 
 # If not running interactively, don't do anything
 [[ "$-" != *i* ]] && return
@@ -88,23 +90,23 @@
 # alias mv='mv -i'
 #
 # Default to human readable figures
-# alias df='df -h'
-# alias du='du -h'
+alias df='df -h'
+alias du='du -h'
 #
 # Misc :)
-# alias less='less -r'                          # raw control characters
-# alias whence='type -a'                        # where, of a sort
-# alias grep='grep --color'                     # show differences in colour
-# alias egrep='egrep --color=auto'              # show differences in colour
-# alias fgrep='fgrep --color=auto'              # show differences in colour
+alias less='less -r'                          # raw control characters
+alias whence='type -a'                        # where, of a sort
+alias grep='grep --color'                     # show differences in colour
+alias egrep='egrep --color=auto'              # show differences in colour
+alias fgrep='fgrep --color=auto'              # show differences in colour
 #
 # Some shortcuts for different directory listings
-# alias ls='ls -hF --color=tty'                 # classify files in colour
-# alias dir='ls --color=auto --format=vertical'
-# alias vdir='ls --color=auto --format=long'
-# alias ll='ls -l'                              # long list
-# alias la='ls -A'                              # all but . and ..
-# alias l='ls -CF'                              #
+alias ls='ls -F --color=tty'                 # classify files in colour
+alias dir='ls --color=auto --format=vertical'
+alias vdir='ls --color=auto --format=long'
+alias ll='ls -l'                              # long list
+alias la='ls -A'                              # all but . and ..
+alias l='ls -CF'                              #
 
 # Umask
 #
```

#### vimの設定

msys2でテキストファイルを編集できるようにvimというテキストエディタを設定します。

まず、設定ファイルのひな形をコピーします。

```text
$ cp /usr/share/vim/vim80/vimrc_example.vim .vimrc
```

以下のコマンドを実行して自動バックアップの無効化、行番号の表示、タブ幅、ビープ音の抑制などを付け加えます。

```text
set nobackup
set noundofile
set number
set expandtab
set ts=4
set sw=4
set visualbell
set noerrorbells
```

MSYS2上で上記内容をペーストしようとして右クリックすると、vimにマウスイベントが取られてうまくいきません。[Shift]を押しながら右クリックしてください。（後述の中ボタンクリックでもペーストできます）

以上でMSYS2のインストールと設定は完了です。
