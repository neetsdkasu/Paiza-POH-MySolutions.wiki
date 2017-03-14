CoffeeScript(Node.js)
=====================
JavaScript(for Web): https://developer.mozilla.org/en-US/docs/Web/JavaScript  
JavaScript Reference(for Web): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference  
Node.js: https://nodejs.org/en/  
Node.js Reference(version 4.x): https://nodejs.org/dist/latest-v4.x/docs/api/  
CoffeeScript: http://coffeescript.org/  

`CoffeeScript`は一部の構文表現が`JavaScript`より簡潔になる。  
構文が変わるだけ(糖衣構文的な？)でプログラムが出来ることやライブラリ等は`JavaScript`と同じで、  
基本的には`JavaScript`や`Node.js`のリファレンスを見ながらコーディングすることとなる。  
つまり`CoffeeScript`で覚える必要があることは構文のみということになる。  
このwikiに必要な情報はその構文の情報か？  

### 注意
`2016/06/14`時点でのPaizaの`CoffeeScript`のバージョンは`1.4.0`ととても**古い**ため、  
最新のドキュメントにあるような**便利な構文が一部使えず**注意が必要である。(最新は`1.10.0`)   
`Node.js`のバージョンは`4.2.2`となっておりこちらにも注意を払う必要がある。  

----

 + [[標準出力|lang CoffeeScript(Node.js)#標準出力]]
 + [[標準入力|lang CoffeeScript(Node.js)#標準入力]]


----

## 標準出力
ref: https://nodejs.org/dist/latest-v4.x/docs/api/console.html  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/console.html#console_console_log_data  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/process.html#process_process_stdout  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_writable_write_chunk_encoding_callback  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/util.html#util_util_format_format  

`Node.js`での標準出力を扱う方法を`CoffeeScript`に書き直せばよいだけ
```CoffeeScript
console.log 'Hello, world!'      # console.logは末尾を改行されるので注意
console.log 'Number is ', 1234   # 並べると連続で表示するらしい。 'Number is 1234' と表示されるらしい(未確認)
console.log 'Number is %d', 1234 # 書式指定もできるあしい。 'Number is 1234' と表示されるらしい(未確認)
myVal = 1234
console.log 'Number is ${myVal}' # 埋め込みもできる？（未確認）
myArr = [1, 2, 3, 4]
console.log myArr    # '1\n2\n3\n4\n' と出力される？（未確認）

process.stdout.write 'Hello, world!' # この方法の場合は末尾に改行は挿入されない
process.stdout.write 'Number is ' + '1234' # Stream.writeはconsole.logのようにカンマ区切りでは連続出力できない(writeの第二引数はエンコーディングの指定である)
process.stdout.write util.format('Number is %d', 1234) # 書式指定する場合
```
----
## 標準入力
ref: https://nodejs.org/dist/latest-v4.x/docs/api/process.html#process_process_stdin  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_readable_resume  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_readable_setencoding_encoding  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_event_data  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_event_end  

`Node.js`での標準入力を扱う方法を`CoffeeScript`に書き直せばよいだけ
```CoffeeScript
allData = ''
# process.stdin.resume()         # 古いバージョンだとresume()が必要らしい？
process.stdin.setEncoding 'utf8'　# エンコーディングの設定必須
process.stdin.on 'data', (chunk) -> allData += chunk.toString() # 入力データが多い場合は複数回に渡って受け取ることがある
process.stdin.on 'end', () ->    # 'end'を持ってして入力の終わりとして処理を開始する
    allLines = allData.split '\n'
    answer = solveProblem allLines
    console.log answer
```