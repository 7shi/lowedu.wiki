
### プリプロセス

プリプロセスでは、マクロの展開やヘッダーファイルの読み込みを行います。
コンパイル時に-Eオプションをつけることで、プリプロセスだけ行った結果を標準出力に出力することができます。

```text
$ vaxcc -E hello.c
# 1 "hello.c"

# 1 "/usr/include/stdio.h"

extern	struct	_iobuf {
	int	_cnt;
	char	*_ptr;
	char	*_base;
	char	_flag;
	char	_file;
} _iob[20];

struct _iobuf	*fopen();
struct _iobuf	*fdopen();
struct _iobuf	*freopen();
long	ftell();
char	*fgets();
# 2 "hello.c"

int main() {
    printf("hello\n");
    return 0;
}
```

今回は、\#includeでstdio.h（標準入出力(standard IO)の構造体が書かれているヘッダーファイル）を読み込んでいます。
\# 1 "/usr/include/stdio.h"から\# 2 "hello.c"までがstdio.hの内容です。
興味がある方は、Unix32Vの/usr/include/stdio.hを確認してみましょう。

C言語を書いたことのある方は、ヘッダーファイルにはprintf()の関数プロトタイプが書かれていると思うかもしれません。K&Rでは関数プロトタイプが宣言されていなくても警告されません。関数を使う前に宣言を行う必要がないため、ヘッダファイルには構造体の宣言のみが書かれています。関数プロトタイプはC89から警告されるようになりました。