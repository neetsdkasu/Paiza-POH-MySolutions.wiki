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
[[Bash|howto 標準入力#bash]] [[C|howto 標準入力#c]] [[C-plusplus|howto 標準入力#c-plusplus]] [[C-sharp|howto 標準入力#c-sharp]] [[COBOL|howto 標準入力#cobol]] [[Clojure|howto 標準入力#clojure]] [[CoffeeScript|howto 標準入力#coffeescript]] [[D|howto 標準入力#d]] [[Erlang|howto 標準入力#erlang]] [[F-sharp|howto 標準入力#f-sharp]] [[Go|howto 標準入力#go]] [[Haskell|howto 標準入力#haskell]] [[Java|howto 標準入力#java]] [[JavaScript|howto 標準入力#javascript]] [[Objective-C|howto 標準入力#objective-c]] [[PHP|howto 標準入力#php]] [[Perl|howto 標準入力#perl]] [[Python2|howto 標準入力#python2]] [[Python3|howto 標準入力#python3]] [[R|howto 標準入力#r]] [[Ruby|howto 標準入力#ruby]] [[Scala|howto 標準入力#scala]] [[Swift|howto 標準入力#swift]] [[VisualBasic|howto 標準入力#visualbasic]]


###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R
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

###Scala
###Swift
###VisualBasic

-------------------------------------------
##指定行数分を改行区切りの文字列配列で取得する
[[Bash|howto 標準入力#bash-1]] [[C|howto 標準入力#c-1]] [[C-plusplus|howto 標準入力#c-plusplus-1]] [[C-sharp|howto 標準入力#c-sharp-1]] [[COBOL|howto 標準入力#cobol-1]] [[Clojure|howto 標準入力#clojure-1]] [[CoffeeScript|howto 標準入力#coffeescript-1]] [[D|howto 標準入力#d-1]] [[Erlang|howto 標準入力#erlang-1]] [[F-sharp|howto 標準入力#f-sharp-1]] [[Go|howto 標準入力#go-1]] [[Haskell|howto 標準入力#haskell-1]] [[Java|howto 標準入力#java-1]] [[JavaScript|howto 標準入力#javascript-1]] [[Objective-C|howto 標準入力#objective-c-1]] [[PHP|howto 標準入力#php-1]] [[Perl|howto 標準入力#perl-1]] [[Python2|howto 標準入力#python2-1]] [[Python3|howto 標準入力#python3-1]] [[R|howto 標準入力#r-1]] [[Ruby|howto 標準入力#ruby-1]] [[Scala|howto 標準入力#scala-1]] [[Swift|howto 標準入力#swift-1]] [[VisualBasic|howto 標準入力#visualbasic-1]]


###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R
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

###Scala
###Swift
###VisualBasic

-------------------------------------------
##残りの全ての入力を改行区切りの文字列配列で取得する
現在の位置からEOFまでの入力データを改行区切りの文字列配列で取得する。  
[[Bash|howto 標準入力#bash-2]] [[C|howto 標準入力#c-2]] [[C-plusplus|howto 標準入力#c-plusplus-2]] [[C-sharp|howto 標準入力#c-sharp-2]] [[COBOL|howto 標準入力#cobol-2]] [[Clojure|howto 標準入力#clojure-2]] [[CoffeeScript|howto 標準入力#coffeescript-2]] [[D|howto 標準入力#d-2]] [[Erlang|howto 標準入力#erlang-2]] [[F-sharp|howto 標準入力#f-sharp-2]] [[Go|howto 標準入力#go-2]] [[Haskell|howto 標準入力#haskell-2]] [[Java|howto 標準入力#java-2]] [[JavaScript|howto 標準入力#javascript-2]] [[Objective-C|howto 標準入力#objective-c-2]] [[PHP|howto 標準入力#php-2]] [[Perl|howto 標準入力#perl-2]] [[Python2|howto 標準入力#python2-2]] [[Python3|howto 標準入力#python3-2]] [[R|howto 標準入力#r-2]] [[Ruby|howto 標準入力#ruby-2]] [[Scala|howto 標準入力#scala-2]] [[Swift|howto 標準入力#swift-2]] [[VisualBasic|howto 標準入力#visualbasic-2]]


###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R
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

###Scala
###Swift
###VisualBasic

-------------------------------------------
##1文字分を文字(文字列)で取得する
[[Bash|howto 標準入力#bash-3]] [[C|howto 標準入力#c-3]] [[C-plusplus|howto 標準入力#c-plusplus-3]] [[C-sharp|howto 標準入力#c-sharp-3]] [[COBOL|howto 標準入力#cobol-3]] [[Clojure|howto 標準入力#clojure-3]] [[CoffeeScript|howto 標準入力#coffeescript-3]] [[D|howto 標準入力#d-3]] [[Erlang|howto 標準入力#erlang-3]] [[F-sharp|howto 標準入力#f-sharp-3]] [[Go|howto 標準入力#go-3]] [[Haskell|howto 標準入力#haskell-3]] [[Java|howto 標準入力#java-3]] [[JavaScript|howto 標準入力#javascript-3]] [[Objective-C|howto 標準入力#objective-c-3]] [[PHP|howto 標準入力#php-3]] [[Perl|howto 標準入力#perl-3]] [[Python2|howto 標準入力#python2-3]] [[Python3|howto 標準入力#python3-3]] [[R|howto 標準入力#r-3]] [[Ruby|howto 標準入力#ruby-3]] [[Scala|howto 標準入力#scala-3]] [[Swift|howto 標準入力#swift-3]] [[VisualBasic|howto 標準入力#visualbasic-3]]


###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R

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

###Scala
###Swift
###VisualBasic

-------------------------------------------
##指定文字数分を1つの文字列で取得する
[[Bash|howto 標準入力#bash-4]] [[C|howto 標準入力#c-4]] [[C-plusplus|howto 標準入力#c-plusplus-4]] [[C-sharp|howto 標準入力#c-sharp-4]] [[COBOL|howto 標準入力#cobol-4]] [[Clojure|howto 標準入力#clojure-4]] [[CoffeeScript|howto 標準入力#coffeescript-4]] [[D|howto 標準入力#d-4]] [[Erlang|howto 標準入力#erlang-4]] [[F-sharp|howto 標準入力#f-sharp-4]] [[Go|howto 標準入力#go-4]] [[Haskell|howto 標準入力#haskell-4]] [[Java|howto 標準入力#java-4]] [[JavaScript|howto 標準入力#javascript-4]] [[Objective-C|howto 標準入力#objective-c-4]] [[PHP|howto 標準入力#php-4]] [[Perl|howto 標準入力#perl-4]] [[Python2|howto 標準入力#python2-4]] [[Python3|howto 標準入力#python3-4]] [[R|howto 標準入力#r-4]] [[Ruby|howto 標準入力#ruby-4]] [[Scala|howto 標準入力#scala-4]] [[Swift|howto 標準入力#swift-4]] [[VisualBasic|howto 標準入力#visualbasic-4]]

###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R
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

###Scala
###Swift
###VisualBasic

-------------------------------------------
##指定バイト数分を1つの文字列で取得する
文字コードは1文字で2バイト以上のものもあるので指定バイト数に注意する。  
(バイト数を間違うと文字エンコーダや文字デコーダがエラーを投げる可能性がある。)    
[[Bash|howto 標準入力#bash-5]] [[C|howto 標準入力#c-5]] [[C-plusplus|howto 標準入力#c-plusplus-5]] [[C-sharp|howto 標準入力#c-sharp-5]] [[COBOL|howto 標準入力#cobol-5]] [[Clojure|howto 標準入力#clojure-5]] [[CoffeeScript|howto 標準入力#coffeescript-5]] [[D|howto 標準入力#d-5]] [[Erlang|howto 標準入力#erlang-5]] [[F-sharp|howto 標準入力#f-sharp-5]] [[Go|howto 標準入力#go-5]] [[Haskell|howto 標準入力#haskell-5]] [[Java|howto 標準入力#java-5]] [[JavaScript|howto 標準入力#javascript-5]] [[Objective-C|howto 標準入力#objective-c-5]] [[PHP|howto 標準入力#php-5]] [[Perl|howto 標準入力#perl-5]] [[Python2|howto 標準入力#python2-5]] [[Python3|howto 標準入力#python3-5]] [[R|howto 標準入力#r-5]] [[Ruby|howto 標準入力#ruby-5]] [[Scala|howto 標準入力#scala-5]] [[Swift|howto 標準入力#swift-5]] [[VisualBasic|howto 標準入力#visualbasic-5]]

###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R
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

###Scala
###Swift
###VisualBasic

-------------------------------------------
##残りの全ての入力を1つの文字列で取得する
現在の位置からEOFまでの入力データを１つの文字列で取得する。  

[[Bash|howto 標準入力#bash-6]] [[C|howto 標準入力#c-6]] [[C-plusplus|howto 標準入力#c-plusplus-6]] [[C-sharp|howto 標準入力#c-sharp-6]] [[COBOL|howto 標準入力#cobol-6]] [[Clojure|howto 標準入力#clojure-6]] [[CoffeeScript|howto 標準入力#coffeescript-6]] [[D|howto 標準入力#d-6]] [[Erlang|howto 標準入力#erlang-6]] [[F-sharp|howto 標準入力#f-sharp-6]] [[Go|howto 標準入力#go-6]] [[Haskell|howto 標準入力#haskell-6]] [[Java|howto 標準入力#java-6]] [[JavaScript|howto 標準入力#javascript-6]] [[Objective-C|howto 標準入力#objective-c-6]] [[PHP|howto 標準入力#php-6]] [[Perl|howto 標準入力#perl-6]] [[Python2|howto 標準入力#python2-6]] [[Python3|howto 標準入力#python3-6]] [[R|howto 標準入力#r-6]] [[Ruby|howto 標準入力#ruby-6]] [[Scala|howto 標準入力#scala-6]] [[Swift|howto 標準入力#swift-6]] [[VisualBasic|howto 標準入力#visualbasic-6]]

###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R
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

###Scala
###Swift
###VisualBasic

-------------------------------------------
##1文字分の文字コード値を取得する
[[Bash|howto 標準入力#bash-7]] [[C|howto 標準入力#c-7]] [[C-plusplus|howto 標準入力#c-plusplus-7]] [[C-sharp|howto 標準入力#c-sharp-7]] [[COBOL|howto 標準入力#cobol-7]] [[Clojure|howto 標準入力#clojure-7]] [[CoffeeScript|howto 標準入力#coffeescript-7]] [[D|howto 標準入力#d-7]] [[Erlang|howto 標準入力#erlang-7]] [[F-sharp|howto 標準入力#f-sharp-7]] [[Go|howto 標準入力#go-7]] [[Haskell|howto 標準入力#haskell-7]] [[Java|howto 標準入力#java-7]] [[JavaScript|howto 標準入力#javascript-7]] [[Objective-C|howto 標準入力#objective-c-7]] [[PHP|howto 標準入力#php-7]] [[Perl|howto 標準入力#perl-7]] [[Python2|howto 標準入力#python2-7]] [[Python3|howto 標準入力#python3-7]] [[R|howto 標準入力#r-7]] [[Ruby|howto 標準入力#ruby-7]] [[Scala|howto 標準入力#scala-7]] [[Swift|howto 標準入力#swift-7]] [[VisualBasic|howto 標準入力#visualbasic-7]]

###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R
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

###Scala
###Swift
###VisualBasic

-------------------------------------------
##指定バイト数分を文字コード値配列で取得する
文字コードは1文字で2バイト以上のものもあるので指定バイト数に注意する。  
(バイト数を間違うと文字エンコーダや文字デコーダがエラーを投げる可能性がある。)    

[[Bash|howto 標準入力#bash-8]] [[C|howto 標準入力#c-8]] [[C-plusplus|howto 標準入力#c-plusplus-8]] [[C-sharp|howto 標準入力#c-sharp-8]] [[COBOL|howto 標準入力#cobol-8]] [[Clojure|howto 標準入力#clojure-8]] [[CoffeeScript|howto 標準入力#coffeescript-8]] [[D|howto 標準入力#d-8]] [[Erlang|howto 標準入力#erlang-8]] [[F-sharp|howto 標準入力#f-sharp-8]] [[Go|howto 標準入力#go-8]] [[Haskell|howto 標準入力#haskell-8]] [[Java|howto 標準入力#java-8]] [[JavaScript|howto 標準入力#javascript-8]] [[Objective-C|howto 標準入力#objective-c-8]] [[PHP|howto 標準入力#php-8]] [[Perl|howto 標準入力#perl-8]] [[Python2|howto 標準入力#python2-8]] [[Python3|howto 標準入力#python3-8]] [[R|howto 標準入力#r-8]] [[Ruby|howto 標準入力#ruby-8]] [[Scala|howto 標準入力#scala-8]] [[Swift|howto 標準入力#swift-8]] [[VisualBasic|howto 標準入力#visualbasic-8]]

###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R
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

###Scala
###Swift
###VisualBasic

-------------------------------------------
##指定文字数分を文字コード値配列で取得する

[[Bash|howto 標準入力#bash-9]] [[C|howto 標準入力#c-9]] [[C-plusplus|howto 標準入力#c-plusplus-9]] [[C-sharp|howto 標準入力#c-sharp-9]] [[COBOL|howto 標準入力#cobol-9]] [[Clojure|howto 標準入力#clojure-9]] [[CoffeeScript|howto 標準入力#coffeescript-9]] [[D|howto 標準入力#d-9]] [[Erlang|howto 標準入力#erlang-9]] [[F-sharp|howto 標準入力#f-sharp-9]] [[Go|howto 標準入力#go-9]] [[Haskell|howto 標準入力#haskell-9]] [[Java|howto 標準入力#java-9]] [[JavaScript|howto 標準入力#javascript-9]] [[Objective-C|howto 標準入力#objective-c-9]] [[PHP|howto 標準入力#php-9]] [[Perl|howto 標準入力#perl-9]] [[Python2|howto 標準入力#python2-9]] [[Python3|howto 標準入力#python3-9]] [[R|howto 標準入力#r-9]] [[Ruby|howto 標準入力#ruby-9]] [[Scala|howto 標準入力#scala-9]] [[Swift|howto 標準入力#swift-9]] [[VisualBasic|howto 標準入力#visualbasic-9]]

###Bash
###C
###C-plusplus
###C-sharp
###COBOL
###Clojure
###CoffeeScript
###D
###Erlang
###F-sharp
###Go
###Haskell
###Java
###JavaScript
###Objective-C
###PHP
###Perl
###Python2
###Python3
###R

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
