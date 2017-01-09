[低レイヤ教育研究会](http://lowedu.connpass.com/)での作業などをまとめていきます。

* [企画](plan)
* [技術書を出版するには](https://gist.github.com/7shi/b4c68e6eaf4e1f514fe1)

## 大まかな作業

1. 【完了】Brainf*ck インタプリタ
1. 【完了】VAX 逆アセンブラ
1. 【完了】VAX インタプリタ（ユーザーモード）
1. 草稿作成（目標年内？） **<-- 今ココ！**
1. 摺合せ（目標年度内？）
1. 持ち込み
1. 手直し・清書
1. 完成

## 途中経過

* [2016年10月7日版Wordファイル](https://1drv.ms/w/s!Ai5Ti8744UX7huZEzrhhSdCawRYUDQ)

## 担当

1. [はじめに](intro)
1. [環境作成手順※未完成](install tools)
1. BF・ASCII
    * [Brain*uck実装案内](brainfuck-implementation-guide)
1. [小さなバイナリ(k+n)](tinybin)
    * [VAXの機械語教材（叩き台）](vaxintro)
1. [BFと対比してフラグやループの説明] (branch-and-flags)
1. calls
    * [libcについて](libc)
    * [スタック、スタックフレーム](stackframe)
    * [エントリマスク](entrymask)
    * [Calls命令](calls)
    * [Ret命令](ret)
1. 簡単なCでシステムコールの説明など
    * => [open/close/readシステムコール](opencloseread)
    * => [creat/lseekシステムコールとf(open/read/write/close/seek)](creatlseek)
    * => [sbrkシステムコール](sbrk)
    * => [accessシステムコール](access)
    * => [statシステムコール](stat)
    * => [chmodシステムコール](chmod)
    * => [fork/waitシステムコール](forkwait)
    * => [execシステムコール](exec)
    * => [exitシステムコール](exit)
1. コマンドの動作確認
    * cat, echo, yes, cal, nm, strip
1. ツールチェイン
    * アセンブラ、プリプロセッサ、コンパイラ、リンカ
    * カーネルビルド
1. シェル
    * ディレクトリのエミュレート: ls, pwd
    * パイプ
    * make
1. 他のCPUとの比較
    *  [PDP-11](PDP11)
    * Alpha
    * x86-64
1. 付録
    * [MSYS2のインストール手順](msys2)
    * 命令リファレンス（必要最小限）
    * システムコールリファレンス
    * MSYS2のインストール手順

以下はその都度説明して章にはしない。

* [ビット・バイトオーダーなど](intro-bin) 元ネタ: [1](http://qiita.com/7shi/items/41d262ca11ea16d85abc), [2](http://qiita.com/7shi/items/6887e7939c0168a0eb21), [3](http://qiita.com/7shi/items/026839b2bc193dbfb0cb)
    * 実地確認はPython
    * 16進数、2進数
    * 符号
    * Java特有のテクニックを紹介

## 完了

* [VAXインタプリタのディストリビューション](https://bitbucket.org/7shi/vaxrun)
    * VAXの逆アセンブラを作る
    * VAXのインタプリタを作る
    * 当時のコンパイラをネイティブで動かす
    * [32Vのディスクイメージからファイルを抜き出す](https://github.com/hiro4669/FileExtractor)
    * [32Vのディスクイメージを見るGUI](https://github.com/hiro4669/VFSViewer)
* PDP-11教材のVAX化: [VAXによる機械語入門](http://qiita.com/7shi/items/e43e8ce0b1a2cadee2a3)
* Brainf*ckの分かりやすい補助教材 → [BrowserでStep実行](https://github.com/quwahara/VisualBrainfuckJs)

## 関連記事

* [ローカルエコーをやめる](noecho)
* [Ancient UNIXのcrt0.sを読む](http://qiita.com/7shi/items/71532036c53d321a2b17)
* [アセンブリ言語のREPL](https://github.com/yrp604/rappel) - この発想はなかった
* [Unix考古学 Truth of the Legend](http://asciidwango.jp/post/142281038535/unix%E8%80%83%E5%8F%A4%E5%AD%A6-truth-of-the-legend)
* [バークレー版UNIXの20年](http://www.oreilly.co.jp/BOOK/osp/OpenSource_Web_Version/chapter03/chapter03.html) ([原文](http://www.oreilly.com/openbook/opensources/book/kirkmck.html))
* [UNIXのCコンパイラ(cとpcc)のソースコード リンク集](http://qiita.com/eggman/items/cbdadc0bb2225dc72fc7)

#### PDP-11

* [PDP-11による機械語入門](http://qiita.com/7shi/items/86724696518df3a174dc)
* [PDP-11エミュレータ実装への道](http://togetter.com/li/909733)

#### VAX

* [VAXの命令表](https://onedrive.live.com/redir?resid=FB45E1F8CE8B532E!9521&authkey=!AGjQl3AwUPZAKbQ&ithint=file%2cxlsx)
* [UNIX/32VによるVAX事始め](http://qiita.com/7shi/items/85c4a43a07152c4322d5)
* [VAXの機械語を総当たり調査](http://qiita.com/7shi/items/7b24ed23fcbea08c3615)
* [MacでのCross-Compiler環境構築手順など](http://quwahara.hatenablog.com/entry/2015/11/09/125128)
* [callsの挙動を調べた](calls)
* [VAX開発への路を辿る1-4 (VAX読み物)](http://www.jsces.org/Issue/backnumber/default_003.html)
* [VAX MACRO and Instruction Set Reference Manual (英語版の命令セットマニュアル)](http://www.itec.suny.edu/scsys/vms/OVMSDOC073/V73/4515/4515pro.html)
* [Call命令のスタック図](http://www.itec.suny.edu/scsys/vms/OVMSDOC072/72final/5843/5843pro_002.html#4512_stack_frame)

浜田直樹氏（[@xylnao11](https://twitter.com/xylnao11)）によるVAXやUNIX/32Vのスライドや記事です。

* [UNIX/32v on SIMH 接触編](http://www.slideshare.net/xylnao/unix32v)（[動画](http://www.youtube.com/watch?v=7ebzB96IKWE#t=3h19m00s)） 2010.2.23
* [UNIX/32V on SIMH 発動編](http://www.slideshare.net/xylnao/unix32-v-20100508) 2010.5.8
* [Dennis M. Ritchieのこと](http://www.tom-yam.or.jp/2238/annex2.html) 2011.12.17

#### Alpha

* [オペコード表](https://1drv.ms/x/s!Ai5Ti8744UX7iHzOuGFJ0JrBFhQN)
* [Alpha Architecture Reference Manual, Fourth Edition](https://archive.org/details/dec-alpha_arch_ref)

#### UNIX V6

* [UNIX V6 インストールガイド](unix6)
* [UNIX V6 File System Viewer](https://bitbucket.org/7shi/v6fs/wiki/Home) （[技術解説](http://d.hatena.ne.jp/n7shi/20101204)）
* [2238 Club](http://www.tom-yam.or.jp/2238/)
* [Voila, voila :: V6 Unix on SIMH](http://gitter.matrix.jp/simh-for-unix/v6-unix-on-simh/)
* [hhw 2010](http://space.geocities.jp/hamesspam/hhwA/index.html) - V6やVAXについてコアな記事がある
* [Installing Unix v6 (PDP-11) on SIMH](http://gunkies.org/wiki/Installing_Unix_v6_%28PDP-11%29_on_SIMH)
* [Decuser's Blogspace: Installing and Using Research Unix Version 6 in SimH PDP-11/40 Emulator](http://decuser.blogspot.jp/2015/11/installing-and-using-research-unix.html)

#### UNIX V7

* [V7カーネルをクロスビルドするためのMakefile](https://bitbucket.org/snippets/7shi/6L8EM)

#### UNIX/32V

* [UNIX/32V インストールガイド](unix32v)

#### NetBSD

将来的にはVAXつながりでたどって行きたい。

* [NetBSD/vax 6.1.5 on simh emulating VAX 11/780](http://dmesgd.nycbug.org/index.cgi?action=dmesgd&do=view&id=2841)
    * [vmb.exeについて](https://twitter.com/tsutsuii/status/660544812467122176)
* [NetBSD/vax 7.0 on simh emulating MicroVAX 3900](http://dmesgd.nycbug.org/index.cgi?action=dmesgd&do=view&id=2842)
    * gccが落ちる（[参考1](https://twitter.com/tsutsuii/status/660263719960600576)、[参考2](https://twitter.com/tsutsuii/status/660271693714227200)）

## サンプル実装

#### Brainf*ck

* http://7shi.bitbucket.org/brainfuck/
* https://gist.github.com/7shi/5080872
* [BrowserでStep実行](https://github.com/quwahara/VisualBrainfuckJs)
* [Command Lineで実行状況をアニメーション](https://github.com/quwahara/Brainfuck/tree/visual)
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

#### VAX インタプリタ

* https://github.com/kusabanachi/VaxInterpreter ([パッチ](https://gist.github.com/7shi/0f4721fc510087c8458d))
* https://github.com/hiro4669/ve3
* https://bitbucket.org/7shi/vax (未完成)

## メモ

[[quwahara]]
