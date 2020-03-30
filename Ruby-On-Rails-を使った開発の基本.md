## MVCモデル
RailsはMVCというデザインパターンを採用していて、それぞれ以下
* M(Model)：Railsからデータベースを操作するためのもの。
* V(View)：見た目やUI/UXに関わるもの。Vueがここ。
* C(Controller)：上２つを制御するもの。

おそらく私がデータベースから値取ってきてControllerからViewに値を渡す流れになると思う。  

<br/>

## Modelについて
Model一つあたり、複数のカラム(アトリビュート)を持ってる。  
例えばGokiモデルとかだったら、
```
Goki
  id: integer
  img: text
  name: text
  description: text
  movement1_id: integer
  movement2_id: integer
```
みたいな感じ。ちなみにModelはいわゆるオブジェクト指向のクラスで、  
インスタンス化することでレコードを追加していく感じ。

`schema.rb`というのがDBに登録されてる全Modelが書いてあるファイルだから、  
そのファイルを見ると今どんなModelがあるのかわかる。

あとModelの名前は絶対に単数形で最初の文字が大文字なのが決まり！

<br/>

## Viewについて
見た目とかUI/UXはRailsだけだと`app/views/`の中にある`~.html.erb`のファイルで書いてた。  
erbはエンベッデッドルビーで、基本htmlだけど`<%  %>`と`<%=  %>`っていう２つの特殊なタグを使うことでhtmlファイルの中にrubyの文がかける。  
例えばテーブルの`<tr>`とかをfor文で回して複数作ったりとかできる。

Vueを使う場合は私も今ちょっと調べただけだけど[この記事](https://qiita.com/t0yohei/items/d516fefaaad69b4022ec)みたいに、
<ol>
  <li>controllerでviewに流す変数を定義</li>
  <li>html.erbでjson形式でvueから取り出せるようにする</li>
  <li>vueのprops?でjsonから値を抽出してそれを使って見た目を整える</li>
</ol>

こんな感じの流れになると思う。

<br/>

## Controllerについて 
`app/controllers/`のところにコントローラーのファイルがある。   
modelからデータ取ってきてここで変数に格納してViewに渡す。  
また、Controllerのクラス内には大まか以下のような名前の関数のどれかがあって、これらのことを**アクション**という。
* index
* new
* create
* edit
* update
* destroy

それで大事なのが、**`controller名/アクション名`がURLになること！**

<br/>

## urlについて
まずそもそもrailsのサーバーは3000番ポートを使ってるから、ブラウザで`localhost:3000/`
を開けば私達のすんばらしいサイトが見れる。  

controllerのところでも書いたとおり`localhost:3000/controller/action名`みたいな感じになってる。  
**アクセスできるURLの一覧はlocalhost:3000/rails/info/routesにアクセスするか、dockerコンテナ内で`rails routes`コマンドを使うと見れる。**

まぁでもおそらく私がController書き終えてマスターにView依頼する時、  
「このURLにアクセスするとこのデータのjsonが返されます」  
みたいに依頼するからルーティング情報見る必要ないかもだけど念の為。

<br/>

## 画像とか
`app/assets/`に画像とかjavascriptとかcssとか入れてたんだけど、Vue使う場合どうなるかわからないやｗ  
置き場所困ったらここかな？ｗ

<br/>

## DB操作(rails console)
DBをいじって中身みたりとかしたいときは、`rails c`をdockerコンテナ内で実行してRailsコンソールを開いて、その中で例えばUserモデルのデータがどんだけあるのかみたいなら`User.all`みたいな感じで打てば見れる！  

見るだけじゃなくて`User.create`みたいに値をコンソールから追加することもできる！  

まぁその他はmysqlのコンテナに入ってmysqlコマンドで色々見たりとかだけど、mysqlに直接データいれたりしちゃうとRailsでどうなるかわからないからrails consoleでデータ作成とかはやってほしい！

<br/>

## Railsの環境について
Rails.env、Railsの環境は３つあって、
* development：普通の開発用
* test：テスト用
* production：リリース用

がある。まぁでも基本developmentしか使わない。

<br/>

## ログの確認
`development.log`というファイルにログが逐次出よくされてる。
* tailコマンド：ファイルの末尾だけ表示
* -fオプション：変更があったらつど更新
これを組み合わせて`tail -f development.log`として最新のログを更新しながら見るのがあるある。

<br/>

## Gemとは
`ruby`のパッケージで、Railsのプラグインみたいなもの。  
Gemfileに使用しているgemが書いてあって、ここに新しくgem入れたい場合は追記して、  
`bundle install`っていうコマンドを打ってgemを取り入れる。　　

Gemfile.lockはgem同士の競合等を調節するためにあって、gemを入れるたびに更新されていくが、自らこのファイルを直接いじることはない。

<br/>

## 結論!
たぶんMVCだけわかれば他あんま気にしなくてもいいのかもしれない！ｗ  
でもgemの存在とrails console、ルーティングは大事かもしれない。