文字列分割
=========
- [[空白文字で全分割|howto 文字列分割#空白文字で全分割]]  
- [[改行で全分割|howto 文字列分割#改行で全分割]]  
- [[指定1文字で全分割|howto 文字列分割#指定1文字で全分割]]  
- [[指定文字列で全分割|howto 文字列分割#指定文字列で全分割]]    
- [[正規表現で全分割|howto 文字列分割#正規表現で全分割]]
- [[1文字に分割|howto 文字列分割#1文字に分割]]  
- [[分割数を指定して分割|howto 文字列分割#分割数を指定して分割]]  
- [[n文字ずつに分割|howto 文字列分割#n文字ずつに分割]]
- [[指定位置で2つに分割|howto 文字列分割#指定位置で2つに分割]]  
- [[区切り文字を複数指定して全分割|howto 文字列分割#区切り文字を複数指定して全分割]]
- [[最初に指定条件を満たした文字位置で2つに分割|howto 文字列分割#最初に指定条件を満たした文字位置で2つに分割]]  
  
--------------------------------------------------
## 空白文字で全分割
 [[Ruby|howto 文字列分割#ruby]]
/ [[Haskell|howto 文字列分割#haskell]]  
### Ruby
スペース、改行、タブ、および連続した空白文字の全部が区切り文字(文字列)になる。戻り値は先頭と末尾の空文字が取り除かれる。
```Ruby
s = " 1 2 3 4\n5 6 7   8 9 \t10 11 12\n"
x = s.split
y = s.split(' ')
z = s.split(nil)
# x = y = z = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12"]
```
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
スペース、改行、タブ、および連続した空白文字の全部が区切り文字(文字列)になる。戻り値は先頭と末尾の空文字が取り除かれる。
```Haskell  
-- Stringタイプ ([Char]タイプ) の場合は
s = " 1 2 3\t4  5 6\n7 8 "
x = words s -- x = ["1","2","3","4","5","6","7","8"] : [String]
-- Data.TextのTextタイプの場合は
import qualified Data.Text as T
s = T.pack " 1 2 3\t4  5 6\n7 8 "
x = T.words s -- x = ["1","2","3","4","5","6","7","8"] : [Text]
```  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## 改行で全分割  
 [[Ruby|howto 文字列分割#ruby-1]]
/ [[Haskell|howto 文字列分割#haskell-1]]  
### Ruby  
[[指定1文字で全分割|howto 文字列分割#指定1文字で全分割]]で`"\n"`や`$/`を指定して分割する。  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
```Haskell
-- Stringタイプ ([Char]タイプ) の場合は
s = "\n 1 2 3\t4\n\n  5 6\n7 8 \n"
x = lines s -- x = [""," 1 2 3\t4","","  5 6","7 8 "] : [String]
-- Data.TextのTextタイプの場合は
import qualified Data.Text as T
s = T.pack "\n 1 2 3\t4\n\n  5 6\n7 8 \n"
x = T.lines s -- x = [""," 1 2 3\t4","","  5 6","7 8 "] : [Text]
```   
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## 指定1文字で全分割  
 [[Ruby|howto 文字列分割#ruby-2]]
/ [[Haskell|howto 文字列分割#haskell-2]]
### Ruby   
```Ruby  
s = "1 2 3 4\n5 6 7   8 9 \t10 11 12"
x = s.split('1') # x = ["", " 2 3 4\n5 6 7   8 9 \t", "0 ", "", " ", "2"]
```  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
~~Stringタイプ([Char]タイプ)では有用な関数は無いのでData.TextモジュールでTextタイプに変換して分割する。~~  
Data.List.Splitというモジュールに`splitOn`と`splitWhen`と`splitOneOf`というList分割できる関数のいずれかを使う 
```Haskell  
import Data.List.Split (splitOn, splitWhen, splitOneOf)

s = ",1,2,345,6,,7,8," 
-- splitOn 文字列で分割
x = splitOn "," s         -- x = ["","1","2","345","6","","7","8",""]
-- splitWhen 文字判定で分割
y = splitWhen (== ',') s  -- y = ["","1","2","345","6","","7","8",""]
-- splitOneOf いずれかの文字で分割
z = splitOneOf "," s      -- z = ["","1","2","345","6","","7","8",""]

-- Data.Textを使う場合
import qualified Data.Text as T
s = T.pack ",1,2,345,6,,7,8," -- s : Text
x = T.split (==',') s -- x = ["","1","2","345","6","","7","8",""] : [Text]
-- 必要があれば unpack　を　map して Stringタイプ([Char]タイプ) に戻せばいい
y = map T.unpack x -- y = ["","1","2","345","6","","7","8",""] : [String] ([[Char]])
```  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## 指定文字列で全分割  
 [[Ruby|howto 文字列分割#ruby-3]]
/ [[Haskell|howto 文字列分割#haskell-3]]
### Ruby
```Ruby  
s = "bc k abcd Efg abc b c xyz bcbc xyz bc"
x = s.split('bc') # x = ["", " k a", "d Efg a", " b c xyz ", "", " xyz "]
```  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
~~Stringタイプ([Char]タイプ)では有用な関数は無いのでData.TextモジュールでTextタイプに変換して分割する。~~   
Data.List.Splitというモジュールに`splitOn`というList分割できる関数を使う  
```Haskell 
import Data.List.Split (splitOn)
s = "bc k abcd Efg abc b c xyz bcbc xyz bc"
d = "bc"
x = splitOn d s -- x = [""," k a","d Efg a"," b c xyz ",""," xyz ",""]

-- Data.Textを使う場合
import qualified Data.Text as T
s = T.pack "bc k abcd Efg abc b c xyz bcbc xyz bc"
d = T.pack "bc"
x = T.splitOn d s -- x = [""," k a","d Efg a"," b c xyz ",""," xyz ",""] : [Text]
-- 必要があれば unpack　を　map して Stringタイプ([Char]タイプ) に戻せばいい
y = map T.unpack x -- y = [""," k a","d Efg a"," b c xyz ",""," xyz ",""] : [String] ([[Char]])
```  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## 正規表現で全分割   
 [[Ruby|howto 文字列分割#ruby-4]]
/ [[Haskell|howto 文字列分割#haskell-4]]
### Ruby  
```Ruby  
s = "bc k abcd Efg abc b c xyz bcbc xyz bc"
x = s.split(/[bc]/) # x = ["", "", " k a", "", "d Efg a", "", " ", " ", " xyz ", "", "", "", " xyz "]
```  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## 1文字に分割  
 [[Ruby|howto 文字列分割#ruby-5]]
/ [[Haskell|howto 文字列分割#haskell-5]]  
### Ruby  
```Ruby  
s = " 1 2\t 345  6\n7 8\n"
x = s.split('')
y = s.split(//)
z = s.each_char.to_a 
# x = y = z = [" ", "1", " ", "2", "\t", " ", "3", "4", "5", " ", " ", "6", "\n", "7", " ", "8", "\n"]
```  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
HaskellのStringはCharの配列なので分割の必要性を感じないが、あえて1文字の文字列に分割するなら。
```Haskell  
s = " 1 2\t 345  6\n7 8\n"
x = [[c] | c <- s] -- x = [" ", "1", " ", "2", "\t", " ", "3", "4", "5", " ", " ", "6", "\n", "7", " ", "8", "\n"]
```
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## 分割数を指定して分割  
 [[Ruby|howto 文字列分割#ruby-6]]
/ [[Haskell|howto 文字列分割#haskell-6]]  
### Ruby
```Ruby
s = "-1-2-3-4-5-6-7--"
x = s.split('-',3)  # x = ["", "1", "2-3-4-5-6-7--"]
y = s.split('-',0)  # y = ["", "1", "2", "3", "4", "5", "6", "7"] 末尾の空文字が除去される
z = s.split('-',-1) # z = ["", "1", "2", "3", "4", "5", "6", "7", "", ""] 末尾の空文字あり
``` 
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## n文字ずつに分割
 [[Ruby|howto 文字列分割#ruby-7]]
/ [[Haskell|howto 文字列分割#haskell-7]]  
### Ruby  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## 指定位置で2つに分割
 [[Ruby|howto 文字列分割#ruby-8]]
/ [[Haskell|howto 文字列分割#haskell-8]]  
### Ruby  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## 区切り文字を複数指定して全分割
 [[Ruby|howto 文字列分割#ruby-9]]
/ [[Haskell|howto 文字列分割#haskell-9]]  
### Ruby  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

--------------------------------------------------
## 最初に指定条件を満たした文字位置で2つに分割
 [[Ruby|howto 文字列分割#ruby-10]]
/ [[Haskell|howto 文字列分割#haskell-10]]  
### Ruby  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Ruby#文字列分割]]  
### Haskell  
_未調査_  
 [[top|howto 文字列分割#文字列分割]]
 [[more|lang Haskell#文字列分割]]  

