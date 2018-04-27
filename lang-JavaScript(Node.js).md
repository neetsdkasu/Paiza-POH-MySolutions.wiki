JavaScript(Node.js)
===================
JavaScript(for Web): https://developer.mozilla.org/en-US/docs/Web/JavaScript  
JavaScript Reference(for Web): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference  
Node.js: https://nodejs.org/en/  
Node.js Reference(version 4.x): https://nodejs.org/dist/latest-v4.x/docs/api/  


----

 + [[標準出力|lang JavaScript(Node.js)#標準出力]]
 + [[標準入力|lang JavaScript(Node.js)#標準入力]]


----

## 標準出力
ref: https://nodejs.org/dist/latest-v4.x/docs/api/console.html  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/console.html#console_console_log_data  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/process.html#process_process_stdout  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_writable_write_chunk_encoding_callback  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/util.html#util_util_format_format  

```JavaScript
console.log('Hello, world!');      // console.logは末尾を改行されるので注意
console.log('Number is ', 1234);   // 並べると連続で表示するらしい。 'Number is 1234' と表示されるらしい(未確認)
console.log('Number is %d', 1234); // 書式指定もできるあしい。 'Number is 1234' と表示されるらしい(未確認)
var myVal = 1234;
console.log('Number is ${myVal}'); // 埋め込みもできる？（未確認）
var myArr = [1, 2, 3, 4];
console.log(myArr);    // '1\n2\n3\n4\n' と出力される？（未確認）

process.stdout.write('Hello, world!'); // この方法の場合は末尾に改行は挿入されない
process.stdout.write('Number is ' + '1234'); // Stream.writeはconsole.logのようにカンマ区切りでは連続出力できない(writeの第二引数はエンコーディングの指定である)
process.stdout.write(util.format('Number is %d', 1234)); // 書式指定する場合
```

----
## 標準入力
ref: https://nodejs.org/dist/latest-v4.x/docs/api/process.html#process_process_stdin  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_readable_resume  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_readable_setencoding_encoding  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_event_data  
ref: https://nodejs.org/dist/latest-v4.x/docs/api/stream.html#stream_event_end  


```JavaScript
var allData = '';
// process.stdin.resume();         // 古いバージョンだとresume()が必要らしい？
process.stdin.setEncoding('utf8');　// エンコーディングの設定必須
process.stdin.on('data', function(chunk) { allData += chunk.toString(); }); // 入力データが多い場合は複数回に渡って受け取ることがある
process.stdin.on('end', function () {    // 'end'を持ってして入力の終わりとして処理を開始する
    var allLines = allData.split('\n');
    answer = solveProblem(allLines);
    console.log(answer);
});
```