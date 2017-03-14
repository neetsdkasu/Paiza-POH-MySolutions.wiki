Haskell
=======  
- [[文字列分割|lang Haskell#文字列分割]]  


--------------------------------------  
## 文字列分割  
ref: <http://hackage.haskell.org/package/base-4.8.1.0/docs/Data-String.html>  
ref: <http://hackage.haskell.org/package/base-4.8.1.0/docs/Data-List.html>    
ref: <https://hackage.haskell.org/package/text-1.2.1.3/docs/Data-Text.html>  
ref: <http://hackage.haskell.org/package/split-0.2.2/docs/Data-List-Split.html>   
+ **空白文字で全分割**  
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
+ **改行で全分割**
```Haskell  
-- Stringタイプ ([Char]タイプ) の場合は
s = "\n 1 2 3\t4\n\n  5 6\n7 8 \n"
x = lines s -- x = [""," 1 2 3\t4","","  5 6","7 8 "] : [String]
-- Data.TextのTextタイプの場合は
import qualified Data.Text as T
s = T.pack "\n 1 2 3\t4\n\n  5 6\n7 8 \n"
x = T.lines s -- x = [""," 1 2 3\t4","","  5 6","7 8 "] : [Text]
```  
+ **指定1文字で全分割**  
~~Stringタイプ([Char]タイプ)では有用な関数は無いのでData.TextモジュールでTextタイプに変換して分割する。~~   
Data.List.Splitモジュールの`splitOn`あるいは`splitWhen`,`splitOneOf`を使う
```Haskell  
import Data.List.Split (splitOn, splitWhen, splitOneOf)

s = ",1,2,345,6,,7,8," 
-- splitOn 文字列で分割
x = splitOn "," s         -- x = ["","1","2","345","6","","7","8",""]
-- splitWhen　文字判定で分割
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
Data.List.SplitもData.Textも無い場合に自作するならこんな感じ？   
__split.hs__: <https://gist.github.com/neetsdkasu/f39a59a11ab5de6d0836>  
+ **指定文字列で全分割**  
~~Stringタイプ([Char]タイプ)では有用な関数は無いのでData.TextモジュールでTextタイプに変換して分割する。~~  
Data.List.Splitモジュールの`splitOn`を使う
```Haskell 
import Data.List.Split (splitOn)
s = "bc k abcd Efg abc b c xyz bcbc xyz bc"
d = "bc"
x = splitOn d s -- x = [""," k a","d Efg a"," b c xyz ",""," xyz ",""]

-- Data.TextにはsplitOnがデフォで存在
import qualified Data.Text as T
s = T.pack "bc k abcd Efg abc b c xyz bcbc xyz bc"
d = T.pack "bc"
x = T.splitOn d s -- x = [""," k a","d Efg a"," b c xyz ",""," xyz ",""] : [Text]
-- 必要があれば unpack　を　map して Stringタイプ([Char]タイプ) に戻せばいい
y = map T.unpack x -- y = [""," k a","d Efg a"," b c xyz ",""," xyz ",""] : [String] ([[Char]])
```
Data.List.SplitもData.Textも無い場合に自作するならこんな感じ？   
__splitOn.hs__: <https://gist.github.com/neetsdkasu/06805437ac983c8b24d7>  

 [[top|lang Haskell#haskell]]

--------------------------------------  

