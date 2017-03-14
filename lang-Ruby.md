Ruby
====  
- [[標準入力|lang Ruby#標準入力]]
- [[変換|lang Ruby#変換]]  
- [[文字列分割|lang Ruby#文字列分割]]  

--------------------------------------  
## 標準入力
[[標準入力の注意事項|lang Ruby#標準入力の注意事項]]  
+ [[1行分を文字列で取得する|lang Ruby#1行分を文字列で取得する]]
+ [[指定行数分を改行区切りの文字列配列で取得する|lang Ruby#指定行数分を改行区切りの文字列配列で取得する]]
+ [[残りの全ての入力を改行区切りの文字列配列で取得する|lang Ruby#残りの全ての入力を改行区切りの文字列配列で取得する]]
+ [[1文字分を文字(文字列)で取得する|lang Ruby#1文字分を文字文字列で取得する]]
+ [[指定文字数分を1つの文字列で取得する|lang Ruby#指定文字数分を1つの文字列で取得する]]
+ [[指定バイト数分を1つの文字列で取得する|lang Ruby#指定バイト数分を1つの文字列で取得する]]
+ [[残りの全ての入力を1つの文字列で取得する|lang Ruby#残りの全ての入力を1つの文字列で取得する]]
+ [[1文字分の文字コード値を取得する|lang Ruby#1文字分の文字コード値を取得する]]
+ [[指定文字数分を文字コード値配列で取得する|lang Ruby#指定文字数分を文字コード値配列で取得する]]
+ [[指定バイト数分を文字コード値配列で取得する|lang Ruby#指定バイト数分を文字コード値配列で取得する]]
+ [[残りの全ての入力を文字コード値配列で取得する|lang Ruby#残りの全ての入力を文字コード値配列で取得する]]
+ [[1バイト分のバイト値を取得する|lang Ruby#1バイト分のバイト値を取得する]]
+ [[指定バイト数分をバイト値配列で取得する|lang Ruby#指定バイト数分をバイト値配列で取得する]]
+ [[残りの全ての入力をバイト値配列で取得する|lang Ruby#残りの全ての入力をバイト値配列で取得する]]
+ [[フォーマット指定で取得する|lang Ruby#フォーマット指定で取得する]] 
+ [[入力の終端(EOF)かどうかの情報を取得する|lang Ruby#入力の終端eofかどうかの情報を取得する]] 
+ [[行単位ループ|lang Ruby#行単位ループ]]

[[top|lang Ruby#ruby]]

### 標準入力の注意事項
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Object.html#C_-S-T-D-I-N>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Object.html#C_-A-R-G-F>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF.html>   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#V_--3C>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#V_STDIN>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html>  
標準入力は  
`IO`クラスのインスタンスとして`Object`クラスで定義されている `STDIN`、  
`ARGF.class`クラスのインスタンスとして`Object`クラスで定義されている `ARGF`、  
`Kernel`モジュールの `$stdin`と`$<`  
の４種類のオブジェクトで扱うことができる。  
これらのオブジェクトを直接使う方法以外で`Kernel`モジュールに定義されているメソッドでも主要な形式でのみ標準入力を取得できる。  
> `STDIN`は`IO`クラスのインスタンスなので`IO`クラスのメソッドを使って入力を処理する。  
> `$<`は`ARGF`の別名でありどちらも`ARGF.class`クラスのメソッドを使って処理する。  
> `IO`クラスも`ARGF.class`クラスも`Enumerable`を継承しているので`Enumerable`のメソッドも使える。   
> (`Enumerable`として使う場合は1行ごとの処理になる)  
> `STDIN`は常にスクリプトの標準入力を表す。  
> `STDIN`は`Kernel`モジュールでインクルードされているので`Object::STDIN`じゃなく直接`STDIN`で呼び出せる。  
> `ARGF`も`Kernel`モジュールでインクルードされているので`Object::ARGF`じゃなく直接`ARGF`で呼び出せる。  
> `ARGF`はスクリプトへのコマンドライン引数が何も無かったとき(`ARGV`が空のとき)に標準入力として扱うことが出来る。  
> `ARGV`の中身が空でないときは`ARGF`は標準入力ではない。 (`ARGV` はコマンドライン引数を格納している配列)  
> `Kernel`モジュールに定義されているメソッドはこの`ARGF`を参照して処理を行うので注意がいる。   
> `$stdin`はどんな値にでも書き換え可能なグローバルな変数であり、初期値が`STDIN`である変数である。  
> すなわち`$stdin`が`STDIN`以外の値のときは標準入力ではない。  

例えばgetsを使う場合、どれも`STDIN`が設定されているならこれらは同等の処理になる。  
```Ruby
s = Object::STDIN.gets   # ObjectクラスのSTDINを使っている、IOクラスのgetsメソッド
s = STDIN.gets           # KernelモジュールからObject::STDINを参照している
s = Object::ARGF.gets    # ARGF.classのインスタンスARGFを使っている、ARGF.classのgetsメソッド
s = ARGF.gets            # KernelモジュールからObject::ARGFを参照している
s = $<.gets              # $< はARGFの別名である、ARGF.gets と同じ
s = gets                 # Kernelモジュールのgetsメソッド、KernelモジュールのARGF.gets と同じ
s = $stdin.gets          # Kernelモジュールの$stdinを使っている
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 1行分を文字列で取得する  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_GETS>   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_READLINE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#M_GETS>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#M_READLINE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_GETS>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READLINE>  
`gets`と`readline`がある。  
この2つの違いは全ての入力の終わり`EOF`に到達したとき`gets`は`nil`を返し、`readline`はエラーを投げる。  
```Ruby
# 入力が
# 1234 ABC
# とすると
# 行末の改行文字も一緒に読み込む
s = STDIN.gets # s = "1234 ABC\n"
# 行末の改行文字を取り除きたいならStringクラスのメソッドのchompを使えばよい
x = s.chomp # x = "1234 ABC"
# 一連の処理をひとまとめにしても書ける
x = STDIN.gets.chomp # x = "1234 ABC"
# readlineを使う
s = STDIN.readline   # s = "1234 ABC\n"
# STDIN以外
s = ARGF.gets    # ARGV.empty? == true のとき (ARGV はコマンドライン引数を格納してる配列)
s = $<.gets      # $< はARGFの別名
s = gets         # Kernelモジュールのgetsメソッド、ARGF.getsと同等の処理
s = $stdin.gets  # $stdin == STDIN のとき
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 指定行数分を改行区切りの文字列配列で取得する  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_EACH>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_EACH>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_TAKE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_FIRST>  
_未編集_  
```Ruby
s = STDIN.each_line.take(5)  # take(5)の代わりにfirst(5)でも可
# eachでも可
s = STDIN.each.take(5)
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 残りの全ての入力を改行区切りの文字列配列で取得する  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_READLINES>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#M_READLINES>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READLINES>  
現在までの読み込んだ位置からEOFまでの入力データを一度に読み込み、改行区切りで配列にする。  
```Ruby
# 入力が
# 5
# a b c d e
# とすると
s = STDIN.readlines # s = ["5\n", "a b c d e\n"]
# 行末の改行文字を取り除きたいならmapで読み込んだ配列の各要素にchompした結果の配列を生成すればよい
x = s.map(&:chomp) # x = ["5", "a b c d e"]
# 一連の処理をひとまとめにしても書ける
x = STDIN.readlines.map(&:chomp) # x = ["5", "a b c d e"]
# STDIN以外
s = ARGF.readlines     # ARGV.empty? == true のとき (ARGV はコマンドライン引数を格納してる配列)
s = $<.readlines       # $< はARGFの別名
s = readlines          # Kernelモジュールのreadlinesメソッド、ARGF.readlinesと同等の処理
s = $stdin.readlines   # $stdin == STDIN のとき
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 1文字分を文字(文字列)で取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_GETC>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_READCHAR>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_GETC>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READCHAR>  
`getc`と`readchar`がある。  
2つの違いは全ての入力の終わり`EOF`のときに`getc`は`nil`を返し、`readchar`はエラーを投げる。  
なお、`Kernel`モジュールに`getc`も`readchar`も定義されてないので注意する。  
```Ruby
# 入力が
# ab
# 123
# として4回読み込むと
s1 = STDIN.getc # s1 = "a"
s2 = STDIN.getc # s2 = "b"
s3 = STDIN.getc # s3 = "\n"
s4 = STDIN.getc # s4 = "1"
# となる
# readchar を使うなら
s1 = STDIN.readchar # s1 = "a"
s2 = STDIN.readchar # s2 = "b"
s3 = STDIN.readchar # s3 = "\n"
s4 = STDIN.readchar # s4 = "1"
# STDIN以外
s = ARGF.getc    # ARGV.empty? == true のとき (ARGV はコマンドライン引数を格納してる配列) 
s = $<.getc      # $< はARGFの別名
s = $stdin.getc  # $stdin == STDIN のとき
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 指定文字数分を1つの文字列で取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_EACH_CHAR>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_EACH_CHAR>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_TAKE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_FIRST>  
_未編集_  
```Ruby
s = STDIN.each_char.take(5) # take(5)の代わりにfirst(5)でも可
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 指定バイト数分を1つの文字列で取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_GETS>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_READLINE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_GETS>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READLINE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#M_GETS>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#M_READLINE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_READ>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READ>   
_未編集_  
```Ruby
# 改行文字を超えて最大 5 bytes 取得
s = STDIN.gets(nil, 5)  # nil の代わりに "" や () でも可
# 改行文字までで最大 5 bytes 取得
s = STDIN.gets(5)
# バリエーション
s = readline(nil, 5)    # 改行文字を超えて取得
s = readline(5)         # 改行文字まで
s = read(5)             # 改行文字を超えて取得、文字エンコードが無視される
# STDIN以外
s = ARGF.gets(5)
s = $<.gets(5)
s = gets(5)
s = $stdin.gets(5)
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 残りの全ての入力を1つの文字列で取得する  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_READ>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READ>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_GETS>   
ref: <http://docs.ruby-lang.org/ja/2.2.0/method/IO/i/readline.html>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#M_GETS>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#M_READLINE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_GETS>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READLINE>  
現在までの読み込んだ位置からEOFまでの入力データを一度に読み込み１つの文字列にする。  
`read`と`gets`と`readline`がある。`gets`と`readline`それらの引数に`nil`を指定することで読み込める。    
`gets`と`readline`の違いは全ての入力の終わり`EOF`に到達したとき`gets`は`nil`を返し、`readline`はエラーを投げる。  
なお、`Kernel`モジュールには`read`は定義されてないので`STDIN`等のオブジェクトを使うか、`gets`等を使う必要がある。 
`read`は文字エンコードを無視したバイトデータを文字列に格納する。   
`gets`と`readline`は文字エンコードに従ってバイトデータを変換してから文字列に格納する。  
```Ruby
# 入力が
# 5
# a b c d e
# とすると
s = STDIN.gets(nil)   # s = "5\na b c d e\n"
# gets(nil)以外
s = STDIN.gets("")        # STDIN.gets(nil) と同等
s = STDIN.gets(())        # 同上
s = STDIN.readline(nil)   # nil の代わりに "" や () でも可
s = STDIN.read            # readは文字エンコードが無視される
# STDIN以外
s = ARGF.gets(nil)      # ARGV.empty? == true のとき (ARGV はコマンドライン引数を格納してる配列)
s = $<.gets(nil)        # $< はARGFの別名
s = gets(nil)           # Kernelモジュールに定義されたgets、 ARGF.gets(nil) と同等の処理
s = $stdin.gets(nil)    # $stdin == STDIN のとき
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 1文字分の文字コード値を取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_EACH_CODEPOINT>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_EACH_CODEPOINT>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_FIRST>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_GETC>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_READCHAR>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_GETC>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READCHAR>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_ORD>  
_未編集_  
```Ruby
c = STDIN.each_codepoint.first
# あるいは
c = STDIN.getc.ord  # 文字として取得してから文字コードに変換する
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 指定文字数分を文字コード値配列で取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_EACH_CODEPOINT>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_EACH_CODEPOINT>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_TAKE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_FIRST>  
_未編集_  
```Ruby
c = STDIN.each_codepoint.take(5) # take(5)の代わりにfirst(5)でも可
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 指定バイト数分を文字コード値配列で取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_GETS>   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_READLINE>   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#M_GETS>   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#M_READLINE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_GETS>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READLINE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_EACH_CODEPOINT>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_ENTRIES>  
_未編集_  
```Ruby
# 改行文字を超えて最大 5 bytes
c = STDIN.gets(nil,5).each_codepoint.to_a # to_aの代わりにentriesでも可
# 改行文字までの最大 5 bytes
c = STDIN.gets(5).each_codepoint.to_a
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 残りの全ての入力を文字コード値配列で取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_EACH_CODEPOINT>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_EACH_CODEPOINT>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_ENTRIES>  
_未編集_  
```Ruby
c = STDIN.each_codepoint.to_a # to_aの代わりにentriesでも可
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 1バイト分のバイト値を取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_GETBYTE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_READBYTE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_GETBYTE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_READBYTE>  
_未編集_  
```Ruby
b = STDIN.getbyte
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 指定バイト数分をバイト値配列で取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_EACH_BYTE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_EACH_BYTE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_TAKE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_FIRST>  
_未編集_  
```Ruby
b = STDIN.each_byte.take(5) # take(5)の代わりにfirst(5)でも可
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 残りの全ての入力をバイト値配列で取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_EACH_BYTE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html#I_EACH_BYTE>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Enumerable.html#I_ENTRIES>  
_未編集_  
```Ruby
b = STDIN.each_byte.to_a  # to_aの代わりにentriesでも可
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### フォーマット指定で取得する
ref: <http://docs.ruby-lang.org/ja/2.2.0/library/scanf.html>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/method/IO/i/scanf.html>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/method/Kernel/i/scanf.html>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/method/String/i/scanf.html#format>  
scanfライブラリを使用するので`require 'scanf'`をソースコードの冒頭等に書いておく必要がある。
`%d`で整数、`%f`で小数、`%s`で1単語、`%c`で1文字、を取得できる。(さらに細かい指定も可能だが詳細はここでは省く)
`scanf`は行単位でなくフォーマット単位での読み込みのため`gets`などの行単位読み込みと組み合わせて使う場合は注意がいる。 
`scanf`は`IO`クラスと`Kernel`モジュールに定義されるが、`ARGF`には定義されないので`ARGF`では`to_io`をする必要がある。  
```Ruby
require 'scanf' # ソースコードの冒頭等にscanfライブラリの使用を宣言しておく
# 入力が
# 123 45
# 67 890
# とすると
# %dを3つ指定すると整数3つ分取得するということになる
v = STDIN.scanf("%d%d%d") # v = [123, 45, 67]  %dを指定したので文字列ではなく整数に自動変換されている
# %dではなく%sを指定した場合は単語(文字列)になる
v = STDIN.scanf("%s%s%s") # v = ["123", "45", "67"]
# フォーマット指定にスペースを含めても無視される
v = STDIN.scanf("%d　　　%d　%d") # v = [123, 45, 67]
# getsと組み合わせて使う場合の注意点
v = STDIN.scanf("%d%d")   # v = [123, 45]
s = STDIN.gets            # s = "\n"  45を読み込んだ直後の改行が読み込まれる、"67 890\n"にはならない。
# 文字数を指定しての読み込みも可能
# 入力が
# abc1234
# のとき
v = STDIN.scanf("%2s%1s%1d%2d%1s") # v = ["ab", "c", 1, 23, "4"]
# STDIN以外
s = scanf("%d")             # Kernelモジュールに定義されたscanf、 STDIN.scanfと同等の処理 (ARGFじゃないことに注意)
s = ARGF.to_io.scanf("%d")  # ARGV.empty? == true のとき、ARGFから呼ぶときはto_ioが必要 
s = $<.to_io.scanf("%d")    # $< はARGFの別名
s = $stdin.scanf("%d")      # $stdin == STDIN のとき
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 入力の終端(EOF)かどうかの情報を取得する
```Ruby
v = STDIN.eof? # EOFなら入力は終わりで v = true、 EOFじゃないなら入力はまだ存在していて v = false 
# STDIN以外
v = ARGF.eof?
v = $<.eof?
v = $stdin.eof?
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]
### 行単位ループ
こういう処理を何と呼べばいいのか分からんが、  
ループの最初で標準入力から1行分を読み込みループ内でその1行を処理する。みたいな。  
```Ruby
# 入力が
# abc
# efg
# XYZ
# とあったとき、各行を左右逆にしてから配列に格納したいとする
a = []
STDIN.each_line do |str|
    a.push(str.chomp.reverse)  # chompは末尾の改行文字を取り除いた文字列を返すメソッド、 reverseは文字列を左右逆にして返すメソッド
end
p a # ["cba", "gfe", "ZYX"] # p は変数の中身を分かりやすい形で表示するメソッド
# ちなみに配列に格納するだけなら、mapを使ってでも処理できる
a = STDIN.map {|str| str.chomp.reverse }
p a # ["cba", "gfe", "ZYX"]
# ブロックwhileを使う
a = []
while STDIN.gets # EOFに到達したときgetsはnilを返すので
    a.push($_.chomp.reverse) # $_ は直近のgetsで読み込まれた内容を保持する特殊なグローバル変数
end
# 修飾子whileを使う
a = []
a.push($_.chomp.reverse) while STDIN.gets
# ブロックuntilを使う
a = []
until STDIN.eof?
    a.push(STDIN.gets.chomp.reverse)
end
# 修飾子untilを使う
a = []
a.push(STDIN.gets.chomp.reverse) until STDIN.eof?
```
 [[top|lang Ruby#ruby]]
 [[category-top|lang Ruby#標準入力]]

--------------------------------------  
## 変換  
### 文字列⇒整数  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_TO_I>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_OCT>   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_HEX>   
```Ruby
s = "1234"
x = s.to_i     # x = 1234 基数を指定しないと10進数として変換される
w = "FF"
y = w.to_i(16) # y = 255  基数の指定
z = w.hex      # z = 255  16進数変換専用のメソッドもある
o = "100"
v = o.oct      # v = 64   8進数変換専用のメソッドもある
```
### 文字列⇒小数 
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_TO_F>  
```Ruby
s = "123.45"
x = s.to_f  # x = 123.45
```
### 整数⇒文字列  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Integer.html#I_TO_S>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Bignum.html#I_INSPECT>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Fixnum.html#I_INSPECT>  
```Ruby
x = 1234
s = x.to_s # s = "1234" 基数を指定しないと10進数として変換される
y = 255
w = y.to_s(16) # w = "ff" 基数を指定
```  
### 小数⇒文字列   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Float.html#I_INSPECT?  
```Ruby  
x = 123.45
s = x.to_s # s = "123.45"
```  
### 整数⇒小数   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Bignum.html#I_TO_F>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Fixnum.html#I_TO_F>  
```Ruby
x = 1234
y = x.to_f # y = 1234
```  
### 小数⇒整数  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Float.html#I_TO_I>  
小数点以下を切り捨てて整数に変換する。  
```Ruby  
x = 123.56
y = x.to_i # y = 123
```  
### 文字⇒文字コード  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_ORD>  
文字列の最初の文字の文字コードを取得する。  
```Ruby  
c = "A"
x = c.ord    # x = 65
s = "ABCXYZ"
y = s.ord    # y = 65
z = s[2].ord # z = 67　部分文字列 s[2] = "C"
```  
### 文字コード⇒文字  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Integer.html#I_CHR>  
```Ruby  
x = 65
c = x.chr # c = "A"
u = x.chr(Encoding::UTF_8) # エンコーディングの指定も可能
```  
[[top|lang Ruby#ruby]]  

--------------------------------------  
## 文字列分割  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_SPLIT>  
### 空白文字で全分割  
スペース、改行、タブ、および連続した空白文字の全部が区切り文字(文字列)になる。戻り値は先頭と末尾の空文字が取り除かれる。
```Ruby  
s = " 1 2 3 4\n5 6 7   8 9 \t10 11 12\n"
x = s.split
y = s.split(' ')
z = s.split(nil)
# x = y = z = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12"]
```  
### 指定1文字で全分割  
```Ruby  
s = "1 2 3 4\n5 6 7   8 9 \t10 11 12"
x = s.split('1') # x = ["", " 2 3 4\n5 6 7   8 9 \t", "0 ", "", " ", "2"]
```
### 指定文字列で全分割
```Ruby  
s = "bc k abcd Efg abc b c xyz bcbc xyz bc"
x = s.split('bc') # x = ["", " k a", "d Efg a", " b c xyz ", "", " xyz "]
```  
### 正規表現で全分割  
```Ruby  
s = "bc k abcd Efg abc b c xyz bcbc xyz bc"
x = s.split(/[bc]/) # x = ["", "", " k a", "", "d Efg a", "", " ", " ", " xyz ", "", "", "", " xyz "]
```  
### 1文字に分割
```Ruby  
s = " 1 2\t 345  6\n7 8\n"
x = s.split('')
y = s.split(//)
z = s.each_char.to_a 
# x = y = z = [" ", "1", " ", "2", "\t", " ", "3", "4", "5", " ", " ", "6", "\n", "7", " ", "8", "\n"]
```  
### 分割数を指定して分割  
```Ruby
s = "-1-2-3-4-5-6-7--"
x = s.split('-',3)  # x = ["", "1", "2-3-4-5-6-7--"]
y = s.split('-',0)  # y = ["", "1", "2", "3", "4", "5", "6", "7"] 末尾の空文字が除去される
z = s.split('-',-1) # z = ["", "1", "2", "3", "4", "5", "6", "7", "", ""] 末尾の空文字あり
``` 
[[top|lang Ruby#ruby]]  