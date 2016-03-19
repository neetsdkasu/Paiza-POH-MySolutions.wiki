標準入力
=======
- [[1行分を文字列で取得する|howto 標準入力#1行分を文字列で取得する]]
- [[指定行数分を改行区切りの文字列配列で取得する|howto 標準入力#指定行数分を改行区切りの文字列配列で取得する]]
- [[残りの全ての入力を改行区切りの文字列配列で取得する|howto 標準入力#残りの全ての入力を改行区切りの文字列配列で取得する]]
- [[1文字分を文字(文字列)で取得する|howto 標準入力#1文字分を文字文字列で取得する]]
- [[指定文字数分を1つの文字列で取得する|howto 標準入力#指定文字数分を1つの文字列で取得する]]
- [[指定バイト数分を1つの文字列で取得する|howto 標準入力#指定バイト数分を1つの文字列で取得する]]
- [[残りの全ての入力を1つの文字列で取得する|howto 標準入力#残りの全ての入力を1つの文字列で取得する]]
- [[1文字分の文字コード値を取得する|howto 標準入力#1文字分の文字コード値を取得する]]
- [[指定文字数分を文字コード値配列で取得する|howto 標準入力#指定文字数分を文字コード値配列で取得する]]
- [[指定バイト数分を文字コード値配列で取得する|howto 標準入力#指定バイト数分を文字コード値配列で取得する]]
- [[残りの全ての入力を文字コード値配列で取得する|howto 標準入力#残りの全ての入力を文字コード値配列で取得する]]
- [[1バイト分のバイト値を取得する|howto 標準入力#1バイト分のバイト値を取得する]]
- [[指定バイト数分をバイト値配列で取得する|howto 標準入力#指定バイト数分をバイト値配列で取得する]]
- [[残りの全ての入力をバイト値配列で取得する|howto 標準入力#残りの全ての入力をバイト値配列で取得する]]
- [[フォーマット指定で取得する|howto 標準入力#フォーマット指定で取得する]]
- [[入力の終端(EOF)かどうかの情報を取得する|howto 標準入力#入力の終端eofかどうかの情報を取得する]]
- [[行単位ループ|howto 標準入力#行単位ループ]]

-------------------------------------------
##1行分を文字列で取得する
[[Bash|#bash]] [[C|#c]] [[C-plusplus|#c-plusplus]] [[C-sharp|#c-sharp]] [[COBOL|#cobol]] [[Clojure|#clojure]] [[CoffeeScript|#coffeescript]] [[D|#d]] [[Erlang|#erlang]] [[F-sharp|#f-sharp]] [[Go|#go]] [[Haskell|#haskell]] [[Java|#java]] [[JavaScript|#javascript]] [[Objective-C|#objective-c]] [[PHP|#php]] [[Perl|#perl]] [[Python2|#python2]] [[Python3|#python3]] [[R|#r]] [[Ruby|#ruby]] [[Scala|#scala]] [[Swift|#swift]] [[VisualBasic|#visualbasic]]

##Bash
##C
##C-plusplus
##C-sharp
##COBOL
##Clojure
##CoffeeScript
##D
##Erlang
##F-sharp
##Go
##Haskell
##Java
##JavaScript
##Objective-C
##PHP
##Perl
##Python2
##Python3
##R
###Ruby
やり方が色々ある。1例を挙げる。他のやり方はmore参照。   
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
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#1行分を文字列で取得する]]

##Scala
##Swift
##VisualBasic

-------------------------------------------
##指定行数分を改行区切りの文字列配列で取得する
[[Bash|#bash-1]] [[C|#c-1]] [[C-plusplus|#c-plusplus-1]] [[C-sharp|#c-sharp-1]] [[COBOL|#cobol-1]] [[Clojure|#clojure-1]] [[CoffeeScript|#coffeescript-1]] [[D|#d-1]] [[Erlang|#erlang-1]] [[F-sharp|#f-sharp-1]] [[Go|#go-1]] [[Haskell|#haskell-1]] [[Java|#java-1]] [[JavaScript|#javascript-1]] [[Objective-C|#objective-c-1]] [[PHP|#php-1]] [[Perl|#perl-1]] [[Python2|#python2-1]] [[Python3|#python3-1]] [[R|#r-1]] [[Ruby|#ruby-1]] [[Scala|#scala-1]] [[Swift|#swift-1]] [[VisualBasic|#visualbasic-1]]

##Bash
##C
##C-plusplus
##C-sharp
##COBOL
##Clojure
##CoffeeScript
##D
##Erlang
##F-sharp
##Go
##Haskell
##Java
##JavaScript
##Objective-C
##PHP
##Perl
##Python2
##Python3
##R
###Ruby
_未調査_ 苦肉策
```Ruby
# 入力が
# 123
# abcd
# XYZ
# とすると 2 行分取得は
s = STDIN.each_line.take(2) # s = ["123\n", "abcd\n"]
# 行末の改行文字を取り除きたいならmapで読み込んだ配列の各要素をchompした結果の配列を生成すればよい
x = s.map(&:chomp) # x = ["123", "abcd"]
# 一連の処理をひとまとめにする
x = STDIN.each_line.take(2).map(&:chomp)  # x = ["123", "abcd"]
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#指定行数分を改行区切りの文字列配列で取得する]]
##Scala
##Swift
##VisualBasic

-------------------------------------------
##残りの全ての入力を改行区切りの文字列配列で取得する
現在の位置からEOFまでの入力データを改行区切りの文字列配列で取得する。  
[[Bash|#bash-2]] [[C|#c-2]] [[C-plusplus|#c-plusplus-2]] [[C-sharp|#c-sharp-2]] [[COBOL|#cobol-2]] [[Clojure|#clojure-2]] [[CoffeeScript|#coffeescript-2]] [[D|#d-2]] [[Erlang|#erlang-2]] [[F-sharp|#f-sharp-2]] [[Go|#go-2]] [[Haskell|#haskell-2]] [[Java|#java-2]] [[JavaScript|#javascript-2]] [[Objective-C|#objective-c-2]] [[PHP|#php-2]] [[Perl|#perl-2]] [[Python2|#python2-2]] [[Python3|#python3-2]] [[R|#r-2]] [[Ruby|#ruby-2]] [[Scala|#scala-2]] [[Swift|#swift-2]] [[VisualBasic|#visualbasic-2]]

##Bash
##C
##C-plusplus
##C-sharp
##COBOL
##Clojure
##CoffeeScript
##D
##Erlang
##F-sharp
##Go
##Haskell
##Java
##JavaScript
##Objective-C
##PHP
##Perl
##Python2
##Python3
##R
###Ruby
やり方が色々ある。1例を挙げる。他のやり方はmore参照。   
```Ruby
# 入力が
# 5
# a b c d e
# とすると
s = STDIN.readlines # s = ["5\n", "a b c d e\n"]
# 行末の改行文字を取り除きたいならmapで読み込んだ配列の各要素をchompした結果の配列を生成すればよい
x = s.map(&:chomp) # x = ["5", "a b c d e"]
# 一連の処理をひとまとめにしても書ける
x = STDIN.readlines.map(&:chomp) # x = ["5", "a b c d e"]
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#残りの全ての入力を改行区切りの文字列配列で取得する]]

##Scala
##Swift
##VisualBasic

-------------------------------------------
##1文字分を文字(文字列)で取得する
[[Bash|#bash-3]] [[C|#c-3]] [[C-plusplus|#c-plusplus-3]] [[C-sharp|#c-sharp-3]] [[COBOL|#cobol-3]] [[Clojure|#clojure-3]] [[CoffeeScript|#coffeescript-3]] [[D|#d-3]] [[Erlang|#erlang-3]] [[F-sharp|#f-sharp-3]] [[Go|#go-3]] [[Haskell|#haskell-3]] [[Java|#java-3]] [[JavaScript|#javascript-3]] [[Objective-C|#objective-c-3]] [[PHP|#php-3]] [[Perl|#perl-3]] [[Python2|#python2-3]] [[Python3|#python3-3]] [[R|#r-3]] [[Ruby|#ruby-3]] [[Scala|#scala-3]] [[Swift|#swift-3]] [[VisualBasic|#visualbasic-3]]

##Bash
##C
##C-plusplus
##C-sharp
##COBOL
##Clojure
##CoffeeScript
##D
##Erlang
##F-sharp
##Go
##Haskell
##Java
##JavaScript
##Objective-C
##PHP
##Perl
##Python2
##Python3
##R
###Ruby
やり方が色々ある。1例を挙げる。他のやり方はmore参照。   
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
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#1文字分を文字文字列で取得する]]

##Scala
##Swift
##VisualBasic

-------------------------------------------
##指定文字数分を1つの文字列で取得する
[[Bash|#bash-4]] [[C|#c-4]] [[C-plusplus|#c-plusplus-4]] [[C-sharp|#c-sharp-4]] [[COBOL|#cobol-4]] [[Clojure|#clojure-4]] [[CoffeeScript|#coffeescript-4]] [[D|#d-4]] [[Erlang|#erlang-4]] [[F-sharp|#f-sharp-4]] [[Go|#go-4]] [[Haskell|#haskell-4]] [[Java|#java-4]] [[JavaScript|#javascript-4]] [[Objective-C|#objective-c-4]] [[PHP|#php-4]] [[Perl|#perl-4]] [[Python2|#python2-4]] [[Python3|#python3-4]] [[R|#r-4]] [[Ruby|#ruby-4]] [[Scala|#scala-4]] [[Swift|#swift-4]] [[VisualBasic|#visualbasic-4]]

##Bash
##C
##C-plusplus
##C-sharp
##COBOL
##Clojure
##CoffeeScript
##D
##Erlang
##F-sharp
##Go
##Haskell
##Java
##JavaScript
##Objective-C
##PHP
##Perl
##Python2
##Python3
##R

###Ruby
_未調査_  苦肉策  
```Ruby
# 入力が
# ab
# 123
# とすると 5 文字分の取得は
s = STDIN.each_char.take(5).join(nil)  # s = "ab\n12"
# ※ take(5)で文字配列になったものをjoin(nil)で結合して文字列にしている
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#指定文字数分を1つの文字列で取得する]]

##Scala
##Swift
##VisualBasic


-------------------------------------------
##指定バイト数分を1つの文字列で取得する
文字コードは1文字で2バイト以上のものもあるので指定バイト数に注意する。  
(バイト数を間違うと文字エンコーダや文字デコーダがエラーを投げる可能性がある。)    
[[Bash|#bash-5]] [[C|#c-5]] [[C-plusplus|#c-plusplus-5]] [[C-sharp|#c-sharp-5]] [[COBOL|#cobol-5]] [[Clojure|#clojure-5]] [[CoffeeScript|#coffeescript-5]] [[D|#d-5]] [[Erlang|#erlang-5]] [[F-sharp|#f-sharp-5]] [[Go|#go-5]] [[Haskell|#haskell-5]] [[Java|#java-5]] [[JavaScript|#javascript-5]] [[Objective-C|#objective-c-5]] [[PHP|#php-5]] [[Perl|#perl-5]] [[Python2|#python2-5]] [[Python3|#python3-5]] [[R|#r-5]] [[Ruby|#ruby-5]] [[Scala|#scala-5]] [[Swift|#swift-5]] [[VisualBasic|#visualbasic-5]]

##Bash
##C
##C-plusplus
##C-sharp
##COBOL
##Clojure
##CoffeeScript
##D
##Erlang
##F-sharp
##Go
##Haskell
##Java
##JavaScript
##Objective-C
##PHP
##Perl
##Python2
##Python3
##R

###Ruby
やり方が色々ある。1例を挙げる。他のやり方はmore参照。   
```Ruby
# 入力が
# ab
# 123
# とすると
# 改行文字を超えての 最大 5 bytes 読み込みは
s = STDIN.gets(nil, 5)  # s = "ab\n12"
# 改行文字を超えないでの 最大 5 bytes 読み込みは
w = STDIN.gets(5)       # w = "ab\n"
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#指定バイト数分を1つの文字列で取得する]]

##Scala
##Swift
##VisualBasic

-------------------------------------------
##残りの全ての入力を1つの文字列で取得する
現在の位置からEOFまでの入力データを１つの文字列で取得する。  
 [[Ruby|howto 標準入力#ruby-6]]
###Ruby
やり方が色々ある。1例を挙げる。他のやり方はmore参照。   
```Ruby
# 入力が
# 5
# a b c d e
# とすると
s = STDIN.gets(nil)   # s = "5\na b c d e\n"
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#残りの全ての入力を1つの文字列で取得する]]

-------------------------------------------
##1文字分の文字コード値を取得する
 [[Ruby|howto 標準入力#ruby-7]]
###Ruby
```Ruby
# 入力が
# abc
# とすると
c = STDIN.each_codepoint.first # c = 97
# あるいは
c = STDIN.getc.ord             # c = 97
```
 [[top|howto 標準入力#標準入力]]

-------------------------------------------
##指定バイト数分を文字コード値配列で取得する
文字コードは1文字で2バイト以上のものもあるので指定バイト数に注意する。  
(バイト数を間違うと文字エンコーダや文字デコーダがエラーを投げる可能性がある。)    
 [[Ruby|howto 標準入力#ruby-8]]
###Ruby
_未調査_ 苦肉策
```Ruby
# 入力が
# ab
# 123
# とすると
# 改行文字を超えての 最大 5 bytes 読み込みは
c = STDIN.gets(nil, 5).each_codepoint.to_a  # c = [97, 98, 10, 49, 50]
# 改行文字を超えないでの 最大 5 bytes 読み込みは
d = STDIN.gets(5).each_code_point.to_a      # d = [97, 98, 10]
```
 [[top|howto 標準入力#標準入力]]

-------------------------------------------
##指定文字数分を文字コード値配列で取得する
 [[Ruby|howto 標準入力#ruby-9]]
###Ruby
```Ruby
# 入力が
# ab
# 123
# とすると
c = STDIN.each_codepoint.take(5) # c = [97, 98, 10, 49, 50]
```
 [[top|howto 標準入力#標準入力]]

-------------------------------------------
##残りの全ての入力を文字コード値配列で取得する
 [[Ruby|howto 標準入力#ruby-10]]
###Ruby
```Ruby
# 入力が
# ab
# 123
# とすると
c = STDIN.each_codepoint.to_a # c = [97, 98, 10, 49, 50, 51, 10]
```
 [[top|howto 標準入力#標準入力]]

-------------------------------------------
##1バイト分のバイト値を取得する
 [[Ruby|howto 標準入力#ruby-11]]
###Ruby
やり方が色々ある。1例を挙げる。他のやり方はmore参照。   
```Ruby
# 入力が
# ab
# 123
# として4回読み込むと
b1 = STDIN.getbyte # b1 = 97
b2 = STDIN.getbyte # b2 = 98
b3 = STDIN.getbyte # b3 = 10
b4 = STDIN.getbyte # b4 = 49
# となる
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#1バイト分のバイト値を取得する]]


-------------------------------------------
##指定バイト数分をバイト値配列で取得する
 [[Ruby|howto 標準入力#ruby-12]]
###Ruby
_未調査_  苦肉策  
```Ruby
# 入力が
# ab
# 123
# とすると
b = STDIN.each_byte.take(5)  # b = [97, 98, 10, 49, 50]
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#指定バイト数分をバイト値配列で取得する]]

-------------------------------------------
##残りの全ての入力をバイト値配列で取得する
 [[Ruby|howto 標準入力#ruby-13]]
###Ruby
```Ruby
# 入力が
# ab
# 123
# とすると
b = STDIN.each_byte.to_a # b = [97, 98, 10, 49, 50, 51, 10]
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#残りの全ての入力をバイト値配列で取得する]]

-------------------------------------------
##フォーマット指定で取得する
単語単位で取得できたり、文字列から数値への変換処理が自動でなされたりと便利なことが多い。  
内部で字句解析が行われているため入力データが多い場合は速度面でやや難がある。  
 [[Ruby|howto 標準入力#ruby-14]]
###Ruby
scanfライブラリを使用するので`require 'scanf'`をソースコードの冒頭等に書いておく必要がある。    
`%d`で整数、`%f`で小数、`%s`で1単語、`%c`で1文字、を取得できる。(さらに細かい指定も可能だが詳細はここでは省く)   
`scanf`は行単位でなくフォーマット単位での読み込みのため`gets`などの行単位読み込みと組み合わせて使う場合は注意がいる。   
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
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#フォーマット指定で取得する]]

-------------------------------------------
##入力の終端(EOF)かどうかの情報を取得する
 [[Ruby|howto 標準入力#ruby-15]]
###Ruby
```Ruby
v = STDIN.eof?   # EOFなら v= true、 EOFじゃないなら v = false
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#入力の終端eofかどうかの情報を取得する]]

-------------------------------------------
##行単位ループ
こういう処理を何と呼べばいいのか分からんが、   
ループの最初で標準入力から1行分を読み込みループ内でその1行を処理する。みたいな。  
 [[Ruby|howto 標準入力#ruby-16]]
###Ruby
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
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#行単位ループ]]
