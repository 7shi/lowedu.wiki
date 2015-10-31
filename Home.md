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

## 関連記事

* [PDP-11の学習資料](https://bitbucket.org/7shi/ikebin/wiki/pdp11) ← VAX化したい
* [UNIX/32VによるVAX事始め](http://qiita.com/7shi/items/85c4a43a07152c4322d5)
* [VAXの機械語を総当たり調査](http://qiita.com/7shi/items/7b24ed23fcbea08c3615)

## サンプル実装

#### Brainf*ck

* http://7shi.bitbucket.org/brainfuck/
* https://gist.github.com/7shi/5080872
* https://github.com/quwahara/VisualBrainfuckJs

#### VAX 逆アセンブラ

* https://bitbucket.org/7shi/vax/src/tip/src/vax/Main.java
* https://gist.github.com/kusabanachi/40795cbed60f65151739
* https://github.com/hiro4669/ve3

#### VAX Hello World

* https://gist.github.com/kusabanachi/1638f5dc5fb93d420067
* https://gist.github.com/kusabanachi/0763408e4397b73036ca

## 関連情報

* [NetBSD/vax 6.1.5 on simh emulating VAX 11/780](http://dmesgd.nycbug.org/index.cgi?action=dmesgd&do=view&id=2841)
* [NetBSD/vax 7.0 on simh emulating MicroVAX 3900](http://dmesgd.nycbug.org/index.cgi?action=dmesgd&do=view&id=2842)
    * gccが落ちる（[参考1](https://twitter.com/tsutsuii/status/660263719960600576)、[参考2](https://twitter.com/tsutsuii/status/660271693714227200)）
