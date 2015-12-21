Haskell
=======  
- [[文字列分割|lang Haskell#文字列分割]]  


--------------------------------------  
##文字列分割  
ref: <http://hackage.haskell.org/package/base-4.8.1.0/docs/Data-String.html>  
ref: <http://hackage.haskell.org/package/base-4.8.1.0/docs/Data-List.html>    
ref: <https://hackage.haskell.org/package/text-1.2.1.3/docs/Data-Text.html>  
+ **空白文字で全分割**  
スペース、改行、タブ、および連続した空白文字の全部が区切り文字(文字列)になる。戻り値は先頭と末尾の空文字が取り除かれる。  
```Haskell  
-- Stringタイプ ([Char]タイプ) の場合は
s = " 1 2 3\t4  5 6\n7 8 "
x = words s -- x = ["1","2","3","4","5","6","7","8"] : [String]
-- Data.TextのTextタイプの場合は
import qualified Data.Text as T
s = T.pack "\n 1 2 3\t4\n\n  5 6\n7 8 \n"
x = T.words s -- x = [""," 1 2 3\t4","","  5 6","7 8 "] : [Text]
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
Stringタイプ([Char]タイプ)では有用な関数は無いのでData.TextモジュールでTextタイプに変換して分割する。  
```Haskell  
import qualified Data.Text as T
s = T.pack ",1,2,345,6,,7,8," -- s : Text
x = T.split (==',') s -- x = ["","1","2","345","6","","7","8",""] : [Text]
-- 必要があれば unpack　を　map して Stringタイプ([Char]タイプ) に戻せばいい
y = map T.unpack x -- y = ["","1","2","345","6","","7","8",""] : [String] ([[Char]])
```  
どうしてもData.Textを使いたくない場合は自前で実装する必要がある（？） 例えばこんな感じ？   
```Haskell  
s = ",1,2,345,6,,7,8,"
x = split (== ',') s -- x = ["","1","2","345","6","","7","8",""]
split :: (a -> Bool) -> [a] -> [[a]]
split f str = loop str where
    loop [] = [[]]
    loop t  = case s of
                  []     -> [w]
                  (_:s') -> w : loop s'
              where
                  (w, s) = break f t
```  
+ **指定文字列で全分割**  
Stringタイプ([Char]タイプ)では有用な関数は無いのでData.TextモジュールでTextタイプに変換して分割する。
```Haskell 
import qualified Data.Text as T
s = T.pack "bc k abcd Efg abc b c xyz bcbc xyz bc"
d = T.pack "bc"
x = T.splitOn d s -- x = [""," k a","d Efg a"," b c xyz ",""," xyz ",""] : [Text]
-- 必要があれば unpack　を　map して Stringタイプ([Char]タイプ) に戻せばいい
y = map T.unpack x -- y = [""," k a","d Efg a"," b c xyz ",""," xyz ",""] : [String] ([[Char]])
```
どうしてもData.Textを使いたくない場合は自前で実装する必要がある（？） 例えばこんな感じ？(かなりダメな感じ)  
```Haskell
import Data.List(isPrefixOf)
s = "bc k abcd Efg abc b c xyz bcbc xyz bc"
d = "bc"
x = splitOn d s -- x = [""," k a","d Efg a"," b c xyz ",""," xyz ",""] : [String]
splitOn :: Eq a => [a] -> [a] -> [[a]]
splitOn [] str = error "splitOn: empty input" -- ruby みたいに文字単位分割するなら [[c] | c <- str]
splitOn d  str = loop str where
    find _ [] = Nothing
    find i s  | isPrefixOf d s = Just i
              | otherwise      = find (i + 1) $ tail s
    len    = length d
    loop t = case find 0 t of
                 Nothing -> [t]
                 Just i  -> w : loop s' where
                     (w, s) = splitAt i t
                     s'     = drop len s
-- isPrefixOfまで自前で用意することは無いだろうとは思うが(そんなにimportが嫌なの！？)
isPrefixOf' :: Eq a => [a] -> [a] -> Bool
isPrefixOf' []     _      = True
isPrefixOf' _      []     = False
isPrefixOf' (x:xs) (y:ys) | x == y    = isPrefixOf' xs ys
                          | otherwise = False
```  
 [[top|lang Haskell#haskell]]

--------------------------------------  

