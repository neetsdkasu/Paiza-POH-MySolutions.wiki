変換
====
型の変換、キャスト。  
- [[文字列⇒整数|howto 変換#文字列整数]]
- [[文字列⇒小数|howto 変換#文字列小数]]
- [[整数⇒文字列|howto 変換#整数文字列]]
- [[小数⇒文字列|howto 変換#小数文字列]]
- [[整数⇒小数|howto 変換#整数小数]]
- [[小数⇒整数|howto 変換#小数整数]]
- [[文字⇒文字コード|howto 変換#文字文字コード]]
- [[文字コード⇒文字|howto 変換#文字コード文字]]


---------------------------------------
## 文字列⇒整数  
 [[Ruby|howto 変換#ruby]]
/ [[Haskell|howto 変換#haskell]]
### Ruby  
```Ruby
s = "1234"
x = s.to_i # x = 1234 基数を指定しないと10進数として変換される
w = "FF"
y = s.to_i(16) # y = 255  基数の指定
```  
 [[top|howto 変換#変換]]
 [[more|lang Ruby#変換]]
### Haskell  
_未調査_   
 [[top|howto 変換#変換]]
 [[more|lang Haskell#変換]]


---------------------------------------
## 文字列⇒小数  
いわゆる浮動小数点数に変換。  
 [[Ruby|howto 変換#ruby-1]]
/ [[Haskell|howto 変換#haskell-1]]
### Ruby  
```Ruby
s = "123.45"
x = s.to_f  # x = 123.45
```   
 [[top|howto 変換#変換]]
 [[more|lang Ruby#変換]]
### Haskell  
_未調査_   
 [[top|howto 変換#変換]]
 [[more|lang Haskell#変換]]


---------------------------------------
## 整数⇒文字列
 [[Ruby|howto 変換#ruby-2]]
/ [[Haskell|howto 変換#haskell-2]]
### Ruby  
```Ruby  
x = 1234
s = x.to_s # s = "1234" 基数を指定しないと10進数として変換される
y = 255
w = y.to_s(16) # w = "ff" 基数を指定
```  
 [[top|howto 変換#変換]]
 [[more|lang Ruby#変換]]
### Haskell  
_未調査_   
 [[top|howto 変換#変換]]
 [[more|lang Haskell#変換]]

---------------------------------------
## 小数⇒文字列
 [[Ruby|howto 変換#ruby-3]]
/ [[Haskell|howto 変換#haskell-3]]
### Ruby  
```Ruby  
x = 123.45
s = x.to_s # s = "123.45"
```  
 [[top|howto 変換#変換]]
 [[more|lang Ruby#変換]]
### Haskell  
_未調査_   
 [[top|howto 変換#変換]]
 [[more|lang Haskell#変換]]

---------------------------------------
## 整数⇒小数
 [[Ruby|howto 変換#ruby-4]]
/ [[Haskell|howto 変換#haskell-4]]
### Ruby  
```Ruby  
x = 1234
y = x.to_f # y = 1234
```  
 [[top|howto 変換#変換]]
 [[more|lang Ruby#変換]]
### Haskell  
_未調査_   
 [[top|howto 変換#変換]]
 [[more|lang Haskell#変換]]

---------------------------------------
## 小数⇒整数
floor/ceil/roundなどの小数点以下の丸め処理をしてから変換するのが望ましい。  
 [[Ruby|howto 変換#ruby-5]]
/ [[Haskell|howto 変換#haskell-5]]
### Ruby  
小数点以下を切り捨てて整数に変換する。  
```Ruby  
x = 123.56
y = x.to_i # y = 123
```  
 [[top|howto 変換#変換]]
 [[more|lang Ruby#変換]]
### Haskell  
_未調査_   
 [[top|howto 変換#変換]]
 [[more|lang Haskell#変換]]

---------------------------------------
## 文字⇒文字コード
 [[Ruby|howto 変換#ruby-6]]
/ [[Haskell|howto 変換#haskell-6]]
### Ruby  
```Ruby  
c = "A"
x = c.ord    # x = 65
s = "ABCXYZ"
y = s.ord    # y = 65
z = s[2].ord # z = 67
```  
 [[top|howto 変換#変換]]
 [[more|lang Ruby#変換]]
### Haskell  
_未調査_   
 [[top|howto 変換#変換]]
 [[more|lang Haskell#変換]]

---------------------------------------
## 文字コード⇒文字
 [[Ruby|howto 変換#ruby-7]]
/ [[Haskell|howto 変換#haskell-7]]
### Ruby  
```Ruby  
x = 65
c = x.chr # c = "A"
```  
 [[top|howto 変換#変換]]
 [[more|lang Ruby#変換]]
### Haskell  
_未調査_   
 [[top|howto 変換#変換]]
 [[more|lang Haskell#変換]]



