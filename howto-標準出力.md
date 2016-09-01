標準出力
=======

 - [[文字列の改行付き出力|howto 標準出力#文字列の改行付き出力]]

-------------------------------------
##文字列の改行付き出力
文字列を出力したあと改行文字を１つ出力する。    
[[Bash|howto 標準出力#bash]] [[C|howto 標準出力#c]] [[C-plusplus|howto 標準出力#c-plusplus]] [[C-sharp|howto 標準出力#c-sharp]] [[COBOL|howto 標準出力#cobol]] [[Clojure|howto 標準出力#clojure]] [[CoffeeScript(Node.js)|howto 標準出力#coffeescriptnodejs]] [[D|howto 標準出力#d]] [[Erlang|howto 標準出力#erlang]] [[F-sharp|howto 標準出力#f-sharp]] [[Go|howto 標準出力#go]] [[Haskell|howto 標準出力#haskell]] [[Java|howto 標準出力#java]] [[JavaScript(Node.js)|howto 標準出力#javascriptnodejs]] [[Objective-C|howto 標準出力#objective-c]] [[PHP|howto 標準出力#php]] [[Perl|howto 標準出力#perl]] [[Python2|howto 標準出力#python2]] [[Python3|howto 標準出力#python3]] [[R|howto 標準出力#r]] [[Ruby|howto 標準出力#ruby]] [[Scala|howto 標準出力#scala]] [[Swift|howto 標準出力#swift]] [[VisualBasic|howto 標準出力#visualbasic]]


###Bash
```Bash
x="abcdefg"
echo $x
```
###C
```C
char x[] = "abcefg";
puts(x);
```
###C-plusplus
```C++
std::string x = "abcdefg";
std::cout << x << std::endl;
```
###C-sharp
```C#
var x = "abcdefg";
System.Console.WriteLine(x);
```
###COBOL
```COBOL
MOVE "abcdefg" TO X.
DISPLAY X.
```
###Clojure
__未調査__  
###CoffeeScript(Node.js)
```CoffeeScript
x = "abcdefg"
console.log x
```
###D
__未調査__  
###Erlang
__未調査__  
###F-sharp
```F#
let x = "abcdefg"
printfn "%s" x
```
###Go
###Haskell
```Haskell
main = do
    let x = "abcdefg"
    putStrLn x
```
###Java
```Java
String x = "abcdefg";
System.out.println(x);
```
###JavaScript(Node.js)
```JavaScript
var x = "abcdefg";
console.log(x);
```
###Objective-C
__未調査__  
###PHP
```PHP
$x = 'abcdefg';
echo $x, PHP_EOL;
```
###Perl
__未調査__  
###Python2
```Python2
x = 'abcdefg'
print x
```
###Python3
```Python3
x = 'abcdefg'
print(x)
```
###R
```R
x <- "abcdefg"
cat(x,sep="\n")
###Ruby
```Ruby
x = "abcdefg"
STDOUT.puts x
```
 [[top|howto 標準入力#標準入力]]
 [[more|lang Ruby#残りの全ての入力をバイト値配列で取得する]]

###Scala
__未調査__  
###Swift
__未調査__  
###VisualBasic
```VisualBasic
Dim x As String = "abcdefg"
System.Console.WriteLine(x)
```
