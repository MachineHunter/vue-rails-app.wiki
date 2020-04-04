## このwikiは？
追加したGemの情報を書き足していくための場。

<br/>

## pry

#### 用途
rails consoleを見やすくしてくれたり、  
便利なコマンドとかを使えるようにしてくれる。

#### show-model
```
show-model [Model]
```
これでModelのカラム情報とかが見れる。

#### show-models
これで全Modelのカラム情報が見れる。

#### Model.all
今入っているそのModelのデータを全部取得して表示

#### Model.find
```
Model.find(1)
Model.find 1
```
これで指定したModelのデータで、idが1のデータを取得できる。  
上下はどちらも同じで、Rubyでは括弧はメソッドでも省略できる。

#### Model.create
```
Model.create(col1:value, col2:value, ...)
```
これで指定したModelにデータを一つ作成できる。

#### Model.new
```
data = Model.new(col1:value, col2:value, ...)
data.save
```
`create`ではなく、このように処理を分割することもできる。  
(やってることはcreateと一緒)

#### show-routes
ルーティング情報を表示。  
(おそらくlocalhost:3000/rails/info/routesを見たほうが早い感はある)

#### reload!
再起動

<br/>

## rspec

#### 用途
railsのテストコードを書くために必須のgemで、めちゃくちゃ重要なgem。  
なにか機能を追加したら、手動でlocalhostとかにアクセスして確認するのではなく、  
rspecでテストコードを書いて試すほうが色々と効率が良いし、circleCIみたいな自動テストも利用可能になる。

#### 使い方
[このわかりやすい記事](https://qiita.com/jnchito/items/42193d066bd61c740612)を参照。

#### 実行方法
マスターも一応テストコードの実行方法だけは覚えておくと便利かも。  
dockerコンテナに入った状態で、以下のように実行する。
```
rspec /spec/[path-to-file]
```
複数ファイル、あるいは`rspec /spec`などで全テストを実行できる。  

#### 注意点
* 実行速度が遅い
* Railsの環境が、開発用のdevelopmentじゃなくてtestを使ってるので使ってるデータベースのテーブルが違う！

<br/>

## jbuilder

#### 用途
[Issue #5](https://github.com/KazuMatsuHack9981/vue-rails-app/issues/5)ではコントローラーに直接jsonを書き込んだが、jbuilderを使うと、別の拡張子が`json.jbuilder`となってるファイルに、より簡単な書き方でjsonを書くことができる。

#### 使い方
[これ参照](https://github.com/KazuMatsuHack9981/my_memos/blob/master/rails/jbuilder.md)

<br/>

## factory-bot

#### 用途
rspecはRAILS_ENV=testのテスト用の環境で動いているため、普段開発してるところでModelにデータを保存してもrspecでは使えない。故に、これを用いてModelのデータを作成する。

#### 使い方
[これ参照](https://github.com/KazuMatsuHack9981/my_memos/blob/master/rails/factorybot.md)

<br/>

## rubocop

#### 用途
インデント崩れや括弧、命名規則などを修正する静的解析ツール。以下は修正用のコマンド。

#### メソッドの括弧
```
rubocop -a --only Style/DefWithParentheses,\
Style/MethodCallParentheses,\
Style/MethodDefParentheses
```

#### インデント崩れ
```
rubocop -a --only Style/IndentationConsistency,\
Style/IndentationWidth,\
Style/MultilineOperationIndentation
```

#### 空行
```
rubocop -a --only Style/EmptyLineBetweenDefs,\
Style/EmptyLines,\
Style/EmptyLinesAroundAccessModifier,\
Style/EmptyLinesAroundBlockBody,\
Style/EmptyLinesAroundClassBody,\
Style/EmptyLinesAroundMethodBody,\
Style/EmptyLinesAroundModuleBody,\
Style/TrailingBlankLines
```

#### コロン/カンマの前後スペース
```
rubocop -a --only 
Style/SpaceAfterColon,\
Style/SpaceAfterComma,\
Style/SpaceAfterNot,\
Style/SpaceAfterSemicolon,\
Style/SpaceAroundEqualsInParameterDefault,\
Style/SpaceBeforeSemicolon
```

#### 行末スペース
```
rubocop -a --only Style/TrailingWhitespace
```

