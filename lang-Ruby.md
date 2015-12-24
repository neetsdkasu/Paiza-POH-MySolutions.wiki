Ruby
====  
- [[標準入力|lang Ruby#標準入力]]
- [[変換|lang Ruby#変換]]  
- [[文字列分割|lang Ruby#文字列分割]]  

--------------------------------------  
##標準入力
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Object.html#C_-S-T-D-I-N>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#V_STDIN>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Kernel.html#V_--3C>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF=2eclass.html>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/ARGF.html>   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html>
標準入力は  
`Object`クラスで定義されている `STDIN`、  
`Kernel`モジュールの `$stdin`と`$<`、  
`ARGF.class`のインスタンスの `ARGF`  
の４種類のオブジェクトで扱うことができる。    　　
> `STDIN`は`IO`クラスのインスタンスなので`IO`クラスのメソッドを使って入力を処理する。  
> `$<`は`ARGF`の別名であり`ARGF.class`のメソッドを使って処理する。  
> `$stdin`は特殊なので後述。  
> これらのオブジェクトを直接使う方法以外でも`Kernel`モジュールに定義されているメソッドでも標準入力を取得できる。
> `STDIN`は常にスクリプトの標準入力を表す。  
> `STDIN`は`Kernel`モジュール内でインクルードされているので`Object::STDIN`じゃなく直接`STDIN`で呼び出せる。  
> `ARGF`はスクリプトへのコマンドライン引数が何も無かったときに標準入力として扱うことが出来る。  
> コマンドライン引数があるとき、ARGFの中身が変更されたときは`ARGF`は標準入力でない。  
> `$stdin`はどんな値にでも書き換え可能なグローバルな変数であり、初期値がSTDINである変数である。  
> `Kernel`モジュールに定義されているメソッドはこの`$stdin`を参照して処理を行うので`$stdin`が書き換えられていないかの注意がいる。   

次の例はどれも`STDIN`が設定されているなら同等の処理になる。  
```Ruby
s = Object::STDIN.gets   # ObjectクラスのSTDINを使っている、IOクラスのgetsメソッド
s = STDIN.gets           # KernelモジュールからObject::STDINを参照している
s = $stdin.gets          # Kernelモジュールの$stdinを使っている
s = gets                 # Kernelモジュールのgetsメソッド、Kernelモジュールの$stdin.gets と同じ
s = ARGF.gets            # ARGF.classのインスタンスARGFを使っている、ARGF.classのgetsメソッド
s = $<.gets              # $< はARGFの別名である
```
+ **1行読み込む**  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/IO.html#I_GETS>  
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
```
1行読み込みの他の例  
```Ruby
s = STDIN.
```

[[top|lang Ruby#Ruby]]

--------------------------------------  
##変換  
+ **文字列⇒整数**  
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
+ **文字列⇒小数**  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_TO_F>  
```Ruby
s = "123.45"
x = s.to_f  # x = 123.45
```
+ **整数⇒文字列**  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Integer.html#I_TO_S>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Bignum.html#I_INSPECT>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Fixnum.html#I_INSPECT>  
```Ruby
x = 1234
s = x.to_s # s = "1234" 基数を指定しないと10進数として変換される
y = 255
w = y.to_s(16) # w = "ff" 基数を指定
```  
+ **小数⇒文字列**   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Float.html#I_INSPECT?  
```Ruby  
x = 123.45
s = x.to_s # s = "123.45"
```  
+ **整数⇒小数**   
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Bignum.html#I_TO_F>  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Fixnum.html#I_TO_F>  
```Ruby
x = 1234
y = x.to_f # y = 1234
```  
+ **小数⇒整数**  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Float.html#I_TO_I>  
小数点以下を切り捨てて整数に変換する。  
```Ruby  
x = 123.56
y = x.to_i # y = 123
```  
+ **文字⇒文字コード**  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_ORD>  
文字列の最初の文字の文字コードを取得する。  
```Ruby  
c = "A"
x = c.ord    # x = 65
s = "ABCXYZ"
y = s.ord    # y = 65
z = s[2].ord # z = 67　部分文字列 s[2] = "C"
```  
+ **文字コード⇒文字**  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/Integer.html#I_CHR>  
```Ruby  
x = 65
c = x.chr # c = "A"
u = x.chr(Encoding::UTF_8) # エンコーディングの指定も可能
```  
[[top|lang Ruby#ruby]]  

--------------------------------------  
##文字列分割  
ref: <http://docs.ruby-lang.org/ja/2.2.0/class/String.html#I_SPLIT>  
+ **空白文字で全分割**  
スペース、改行、タブ、および連続した空白文字の全部が区切り文字(文字列)になる。戻り値は先頭と末尾の空文字が取り除かれる。
```Ruby  
s = " 1 2 3 4\n5 6 7   8 9 \t10 11 12\n"
x = s.split
y = s.split(' ')
z = s.split(nil)
# x = y = z = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12"]
```  
+ **指定1文字で全分割**  
```Ruby  
s = "1 2 3 4\n5 6 7   8 9 \t10 11 12"
x = s.split('1') # x = ["", " 2 3 4\n5 6 7   8 9 \t", "0 ", "", " ", "2"]
```
+ **指定文字列で全分割**
```Ruby  
s = "bc k abcd Efg abc b c xyz bcbc xyz bc"
x = s.split('bc') # x = ["", " k a", "d Efg a", " b c xyz ", "", " xyz "]
```  
+ **正規表現で全分割**  
```Ruby  
s = "bc k abcd Efg abc b c xyz bcbc xyz bc"
x = s.split(/[bc]/) # x = ["", "", " k a", "", "d Efg a", "", " ", " ", " xyz ", "", "", "", " xyz "]
```  
+ **1文字に分割**
```Ruby  
s = " 1 2\t 345  6\n7 8\n"
x = s.split('')
y = s.split(//)
z = s.chars 
# x = y = z = [" ", "1", " ", "2", "\t", " ", "3", "4", "5", " ", " ", "6", "\n", "7", " ", "8", "\n"]
```  
+ **分割数を指定して分割**  
```Ruby
s = "-1-2-3-4-5-6-7--"
x = s.split('-',3)  # x = ["", "1", "2-3-4-5-6-7--"]
y = s.split('-',0)  # y = ["", "1", "2", "3", "4", "5", "6", "7"] 末尾の空文字が除去される
z = s.split('-',-1) # z = ["", "1", "2", "3", "4", "5", "6", "7", "", ""] 末尾の空文字あり
``` 
[[top|lang Ruby#ruby]]  