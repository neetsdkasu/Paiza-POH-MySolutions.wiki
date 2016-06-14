CoffeeScript(Node.js)
=====================

##標準入力
```CoffeeScript
allData = ''
# process.stdin.resume()         # 古いバージョンだとresume()が必要らしい？
process.stdin.setEncoding 'utf8'　# エンコーディングの設定必須
process.stdin.on 'data', (chunk) -> allData += chunk.toString() # 入力データが多い場合は複数回に渡って送信される
process.stdin.on 'end', () ->    # 'end'を持ってして入力の終わりとして処理を開始する
    allLines = allData.split '\n'
    answer = solveProblem allLines
    console.log answer
```