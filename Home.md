[低レイヤ教育研究会](http://lowedu.connpass.com/)での作業などをまとめていきます。

* [企画](plan)
* [技術書を出版するには](https://gist.github.com/7shi/b4c68e6eaf4e1f514fe1)

## 大まかな作業

1. Brainf*ck インタプリタ
2. VAX 逆アセンブラ
3. VAX インタプリタ（ユーザーモード）

## TODO

* オリエンテーション
* Brainf*ckの分かりやすい補助教材
* VAXの逆アセンブラを作る手順
* VAXのインタプリタを作るための素材
* PDP-11教材のVAX化
* 当時のコンパイラをネイティブで動かす
* ディスクイメージからファイルを取り出す

## 関連記事

* [ローカルエコーをやめる](noecho)

#### PDP-11

* [PDP-11による機械語入門](http://qiita.com/7shi/items/86724696518df3a174dc) ← VAX化したい

#### VAX

* [VAXの命令表](https://onedrive.live.com/redir?resid=FB45E1F8CE8B532E!9521&authkey=!AGjQl3AwUPZAKbQ&ithint=file%2cxlsx)
* [UNIX/32VによるVAX事始め](http://qiita.com/7shi/items/85c4a43a07152c4322d5)
* [VAXの機械語を総当たり調査](http://qiita.com/7shi/items/7b24ed23fcbea08c3615)
* [MacでのCross-Compiler環境構築手順など](http://quwahara.hatenablog.com/entry/2015/11/09/125128)
* [32Vのイメージディスクからファイルを抜き出す](https://github.com/hiro4669/FileExtractor)

#### UNIX V6

* [UNIX V6 インストールガイド](unix6)
* [UNIX V6 File System Viewer](https://bitbucket.org/7shi/v6fs/wiki/Home) （[技術解説](http://d.hatena.ne.jp/n7shi/20101204)）

#### UNIX/32V

ソース: http://minnie.tuhs.org/cgi-bin/utree.pl?file=32V

[SIMH](http://simh.trailing-edge.com/) V3.9-0ではうまく動かない（[参照](https://twitter.com/7shi/status/661512014733250560)）。V3.8-1推奨。Macでは`-O2`を外す。

* http://simh.trailing-edge.com/sources/
    * ソース: [simhv38-1.zip](http://simh.trailing-edge.com/sources/simhv38-1.zip)
    * Windowsバイナリ: [simhv38-1-exe.zip](http://simh.trailing-edge.com/sources/simhv38-1-exe.zip)

インストール手順

* http://zazie.tom-yam.or.jp/starunix/
* [Installing 32v on SIMH - Computer History Wiki](http://gunkies.org/wiki/Installing_32v_on_SIMH)

動作状況

* [edでhello.cを打ち込んで、ccでビルドしてハローワールド](https://twitter.com/7shi/status/661578020948307968)

## サンプル実装

#### Brainf*ck

* http://7shi.bitbucket.org/brainfuck/
* https://gist.github.com/7shi/5080872
* https://github.com/quwahara/VisualBrainfuckJs - BrowserでStep実行できます
* https://github.com/quwahara/Brainfuck/tree/visual - Command Lineで実行状況をアニメーションします
* https://gist.github.com/hitsuji71gth/0f7d185569cfc9373c20

#### VAX 逆アセンブラ

* https://bitbucket.org/7shi/vax/src/tip/src/vax/Main.java
* https://gist.github.com/kusabanachi/40795cbed60f65151739
* https://github.com/hiro4669/ve3
* https://github.com/kanorimon/vax
* https://github.com/hitsuji71gth/VaxDisasm

#### VAX Hello World

* https://gist.github.com/kusabanachi/1638f5dc5fb93d420067
* https://gist.github.com/kusabanachi/0763408e4397b73036ca
* https://gist.github.com/7shi/4c05ba4335eba3876834

## 関連情報

* [NetBSD/vax 6.1.5 on simh emulating VAX 11/780](http://dmesgd.nycbug.org/index.cgi?action=dmesgd&do=view&id=2841)
    * [vmb.exeについて](https://twitter.com/tsutsuii/status/660544812467122176)
* [NetBSD/vax 7.0 on simh emulating MicroVAX 3900](http://dmesgd.nycbug.org/index.cgi?action=dmesgd&do=view&id=2842)
    * gccが落ちる（[参考1](https://twitter.com/tsutsuii/status/660263719960600576)、[参考2](https://twitter.com/tsutsuii/status/660271693714227200)）

## 雑記

関連記事に移しました。