# ローカルエコーをやめる

ttyの挙動を変更するラッパースクリプト。

/usr/local/bin/noecho
```sh
#!/bin/sh
stty cbreak raw -echo min 0
$@
stty cooked echo
```

#### 使用例

[Ctrl]+[C]も効かなくなり文字コード`3`として処理されるため、それを見て終了。

```text
$ cat Test.java
class Test {
    public static void main(String[] args) throws Exception {
        int ch;
        while ((ch = System.in.read()) != 3) {
            if (ch != -1) System.out.printf("[%c]", ch);
        }
    }
}
$ javac Test.java
$ noecho java Test
[a][b][c]
```
