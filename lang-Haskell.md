Haskell
=======  
- [[文字列分割|lang Haskell#文字列分割]]  


--------------------------------------  
##文字列分割  
※文字列StringはCharのListのことなのでList操作を使った処理もできる  
link: <https://downloads.haskell.org/~ghc/7.6-latest/docs/html/libraries/base-4.6.0.1/Data-String.html>  
link: <https://downloads.haskell.org/~ghc/7.6-latest/docs/html/libraries/base-4.6.0.1/Data-List.html>   
+ **空白文字で全分割**  
スペース、改行、タブ、および連続した空白文字の全部が区切り文字(文字列)になる。戻り値は先頭と末尾の空文字が取り除かれる。  
```Haskell  
s = " 1 2 3\t4  5 6\n7 8 "
x = words s -- x = ["1","2","3","4","5","6","7","8"]
```  
+ **改行で全分割**
```Haskell  
s = "\n 1 2 3\t4\n\n  5 6\n7 8 \n"
x = lines s -- x = [""," 1 2 3\t4","","  5 6","7 8 "]
```  
[[top|lang Haskell#haskell]]

--------------------------------------  

