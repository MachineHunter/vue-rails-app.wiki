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

## jbuilder

#### 用途
[Issue #5](https://github.com/KazuMatsuHack9981/vue-rails-app/issues/5)ではコントローラーに直接jsonを書き込んだが、jbuilderを使うと、別の拡張子が’json.jbuilder’となってるファイルに、より簡単な書き方でjsonを書くことができる。