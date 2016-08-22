1.  [VAXの基礎知識](tinybin1)

    * メモリ
        * 仮想アドレス空間
    * CPU
        * レジスタ
            * 汎用レジスタ
            * 専用レジスタ
            * プロセッサ・ステータス・ロングワード
    * プログラムの実行
        * vaxrun
    * バイナリ
        * バイナリエディタ
    * アセンブリ言語
        * 命令形式
            * オペコード
            * オペランド
            * ラベル
            * コメント
        * セクション
        * 式
        * アドレッシングモード
        * REPL
    * C言語
        * vaxcc
        * vaxas
        * vaxrun
        * vaxdis

2.  [バイナリを作ろう](tinybin4)

    * C言語（printf）で"hello"
        * vaxcc
        * vaxas
        * vaxrun
        * vaxdis
    * C言語（write）で"hello"
        * vaxcc
        * vaxas
        * vaxrun
        * vaxdis
    * アセンブリ言語で"hello"
        * vaxas
        * vaxrun
        * vaxdis

3.  [バイナリを分析しよう](tinybin2)

    * ファイルサイズの縮小
        * vaxstrip
    * バイナリダンプ
        * バイナリのフォーマット
            * ヘッダ
            * テキスト領域
            * データ領域
        * hexdump
        * 作ってみよう
    * メモリダンプ
        * メモリマップ
        * vaxmem
        * 作ってみよう
    * 逆アセンブラ
        * vaxdis
        * 作ってみよう
    * バイナリの実行
        * vaxrun
        * 作ってみよう

6.  [少しずつ分析できるバイナリコードを増やしてみよう](tinybin3)

    * 数値をメモリに書き込む
    * ディスプレースメント
    * レジスタの値をメモリに書き込む
    * アドレスを直接指定
    * movb/movw
    * バイト命令
    * 引き算

[メモ](tinybin99)
