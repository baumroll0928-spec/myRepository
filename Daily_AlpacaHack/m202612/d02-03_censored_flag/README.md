# censored flag

## はじめに

2年目の最初の問題を担当させていただきちょっと嬉しいbaumroll1234です、こんばんは。

この問題のタイトルにある`censored`は「検閲された」という意味です。

今回の問題は、発想の転換を必要とするものであり、私が好きな謎解き的要素をもつものになっています。

## 問題

🦙<フラグはコメントに書いてあるパカ

server.py
```py
def main():
    try:
        file_name = input("file name(e.g. hello.txt)> ").strip()
    except:
        return

    if not file_name:
        print("Error: No file name has been entered.")
        return

    base_dir = Path(__file__).resolve().parent
    path = (base_dir / file_name).resolve()

    if not path.is_relative_to(base_dir):
        print("Error: Do not path traversal attack!")
        return

    if not path.exists():
        print("Error: File dose not exist.")
        return

    with open(path, "r") as f:
        text = f.read()

    print(re.sub(r"Alpaca\{.+?\}", "Alpaca{*** dummy ***}", text))

if __name__ == "__main__":
    main() # Alpaca{REDACTED}
```

hello.txt
```
Hello!
```

alpaca.txt
```
Welcome to the Daily AlpacaHack!
The flag format is, in principle, `Alpaca{sample}`.
We hope you enjoy it.
```
※ in principle = 原則として

## 概要

ファイル名の入力を求められるので、`hello.txt`や`alpaca.txt`を入力すると、その内容のフラグっぽい部分をマスキングしたうえで表示されるようになっています。

また、パストラバーサル攻撃の対策がされていて、`server.py`が配置されている`/app`ディレクトリの外には脱出できないようになっています。

フラグが書かれた`flag.txt`のようなファイルやフラグを保持する環境変数等は無く、`server.py`にもフラグを出力するような処理はありません。

問題文でアルパカが言っているように、フラグはただ`server.py`のコメントに書かれているだけのようですが、どうすればこれを得ることができるのでしょうか？

## 方針

main関数内で捕捉されない例外を起こし、Tracebackの情報からフラグを得る。

## 解法

`hello.txt`や`alpaca.txt`だけでなく、ソースファイル`server.py`もまたテキストファイルです。

よって、ファイル名に`server.py`を入力すると、ソースコードが表示されますが、
```
file name(e.g. hello.txt)> server.py
from pathlib import Path
import re

def main():
    略

if __name__ == "__main__":
    main() # Alpaca{*** dummy ***}
```
のように肝心なところがマスキングされてしまい、フラグを得ることができません。

別の方法を考える必要があります。

ところで、フラグを含むコメント
```py
    main() # Alpaca{REDACTED}
```
の行に注目してください。

もし、このmain関数の中で捕捉できない例外が発生した場合、Tracebackが発生し、この部分のソースコードがそのままリークされると考えられます。

※関数内で補足されない例外が発生した場合、補足されるまで上がっていき、最後まで補足されない場合はTracebackが発生して処理が落ちてしまいますが、通常このような場合関数の呼び出しに関わった行がTraceback情報に含まれるようになっています。（あまり多いと省略されてしまうようです。）

Dockerfileを見ても、
```
CMD ["socat", "-T60", "TCP-L:1337,fork,reuseaddr", "EXEC:'python3 -u server.py',stderr"]
```
のように`stderr`をつけて実行しているので、エラーメッセージを確認することができるでしょう。

では、具体的にはどうすればそのような例外が発生するのでしょうか？

main関数を順に見ていきましょう。main関数では概ね下記のようなことをしています。

- ファイル名入力
- ファイル名入力チェック
- パス組み立て
- パストラバーサル防止
- ファイル存在チェック
- ファイル内容読み込み
- マスキング出力

まずファイル名の入力部分
```py
    try:
        file_name = input("file name(i.g. hello.txt)> ").strip()
    except:
        return
```
については、try-exceptできっちり例外を捕捉して落としているので、Ctrl+Cを入力して`KeyboardInterrupt`を起こすなど入力の時点で何らかの例外を起こしてもダメそうです。

※それ以前にCtrl+Cを押すとnc自体が落ちてしまいますが、何か他の方法があるかもしれないので念のためブロックしてあるというのと、ローカルで直接実行したときと挙動が変わってしまうのを防ぐために、try-exceptで括ってあります。

次に、入力チェックの
```py
    if not file_name:
        print("Error: No file name has been entered.")
        return
```
の部分は、入力が空でないかどうかを調べています。

これにより、何かしらの入力が必要になります。

続いて、パス組み立ての
```py
    base_dir = Path(__file__).resolve().parent
    path = (base_dir / file_name).resolve()
```
の部分ですが、pathlibライブラリを使ってディレクトリやファイルのパスを組み立てています。

まず`base_dir`にソースコードがあるディレクトリ（ここでは`/app`）を指定し、`file_name`を結合したものを、resolve()で正規化（`../`や無駄な`./`、シンボリックリンクなどを処理したうえで絶対パスに変換してくれる）しています。

パストラバーサル攻撃防止の
```py
    if not path.is_relative_to(base_dir):
        print("Error: Do not path traversal attack!")
        return
```
の部分は、正規化した`path`が`base_dir`の配下であるかを調べています。

これにより、`/app`ディレクトリの外のパスを指定すると、その存在の有無にかかわらず弾かれてしまいます。

その後のファイル存在チェック
```py
    if not path.exists():
        print("Error: File dose not exist.")
        return
```
の部分ですが、これには問題点があります。

それは、.existes()がファイルではなくディレクトリやシンボリックリンクが存在しても`True`を返してしまう点です。

※本来は.is_file()を使うべきです。また、必要に応じてファイルに読み取り権限があるかも確認するのがベターでしょう。

そこで、もしfile nameの指定で実在するディレクトリを指定できたと仮定します。

そうすると、そのパスは存在するので.existes()は`True`になるものの、
```py
    with open(path, "r") as f:
        data = f.read()
```
で、ディレクトリをファイルのように開こうとするので、例外を発生させることができます。

ですが、パストラバーサル攻撃がブロックされているうえに、`/app`の中には`hello.txt`, `alpaca.txt`, `server.py`しかなく、サブディレクトリはありません。

なので、`/app`そのものを指定する必要があります。

空文字列の入力は入力チェックで弾かれてしまうのでできませんが、例えば
```
file name(e.g. hello.txt)> .
```
```
file name(e.g. hello.txt)> ./
```
```
file name(e.g. hello.txt)> abc/..
```
```
file name(e.g. hello.txt)> ../app
```
```
file name(e.g. hello.txt)> /app
```
などを入力することで、`/app`を指定することができます。

※os.path.joinと同様に、pathlibの`/`を使った結合でも絶対パスを結合しようとするとそれまでのパスが無視されるようです。

```
$ nc localhost 1337
file name(e.g. hello.txt)> .
Traceback (most recent call last):
  File "/app/server.py", line 31, in <module>
    main() # Alpaca{REDACTED}
    ~~~~^^
  File "/app/server.py", line 25, in main
    with open(path, "r") as f:
         ~~~~^^^^^^^^^^^
IsADirectoryError: [Errno 21] Is a directory: '/app'
```

## ソルバー

```py
from pwn import remote

HOST, PORT = "localhost", 1337
#HOST, PORT = "34.170.146.252", 12345
p = remote(HOST, PORT)

p.sendlineafter(b'> ', b'.')
res = p.recvall(timeout=3).decode()
m = re.search(r"Alpaca\{.+?\}", res)
if m:
    print(f"Flag: {m.group()}")
else:
    print("Flag not found.")
```

## おわりに

ファイル表示機能を使うと思ったら、実は例外を起こすのが正解だったという今回の問題、いかがでしたでしょうか？

この問題を作ったきっかけは、たまたま例外発生時のTracebackをみて、うまく例外を起こさせればコメントごとソースコードが漏れるのでは？と気づいたことでした。

そういう視点で見ていると、CTFの問題のネタって意外と身近なところに転がっているものなのかもしれませんね。

今後もそのようなネタを集めて問題に落とし込んでいきたいものです。

実務上の注意点としては、

- エラー処理（例外の補足も含む）をしっかり実装し、十分に単体テストを行う
- ユーザーに対するエラーメッセージ出力の必要性を十分に検討し、必要なければ抑制する
- そもそも見られてまずいことをソースコード（コメントも含む）に書かない

といったところでしょうか。
