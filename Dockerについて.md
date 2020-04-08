## Dockerの特徴
* コンテナ型仮想化  
  仮想マシンほどは大きくない小さな**コンテナ**を作る。今回の場合、一つのコンテナにlinux上にRailsを構築したwebコンテナとlinuxの上にmysqlを入れたdbコンテナを使用。
* Infrastructure as Code  
  Dockerfileとかdocker-compose.ymlの中を見るとわかる通り、環境構築をコード化(要はインストールするコマンドとかを書き連ねたバッチ処理)して管理するため、環境を共有しやすい。

<br/>

## Dockerとdocker-compose
Dockerはコンテナが作れますよとかいう基本的なサービスで、docker-composeは**複数の**Dockerコンテナを連携させて動かすためのもの。
* Dockerfile：コンテナ内の環境構築のコードが書いてある。(rails, vueをインストールして、~のコマンドインストールして...など)
* docker-compose.yml：コンテナのポートへのバインド、コンテナのディレクトリとローカルのディレクトリを同期、webコンテナのdbにdbコンテナのdbを使うなど

<br/>

## Dockerイメージ
railsを含んだubuntuとかapacheが入ったiosみたいな大元の設定/環境をまとめた？もの。rubyイメージの上に私達のRailsのイメージが構築されたりみたいに、他のイメージをもとに作られたりしてて独立してないから削除する時注意が必要。

<br/>

## 主要Dockerコマンド
以降`d=docker`, `dc=docker-compose`で略す
* dc up -d：docker-compose.ymlをもとに関連するコンテナを一斉起動。-dでバックグランド実行、無しならログとか見れる。
* dc exec web [command]：コンテナの外からコンテナ内のコマンドを起動。よく使うのが`dc exec web bash`でwebコンテナ内に入る。
* dc stop：docker-compose.ymlをもとに関連するコンテナを一斉停止
* d ps -a：Dockerコンテナ一覧表示
* d images：Dockerイメージ一覧表示
* d rm [container id]：コンテナ削除
* d rmi [image id]：イメージ削除

<br/>

## docker-composeのupとかbuildとかの違い
||image構築|コンテナ構築|コンテナ起動|
|:-:|:-:|:-:|:-:|
|build|〇|×|×|
|up|△|〇|〇|
|start|×|×|〇|
|run|〇|〇|〇|

詳しくは[この記事](https://qiita.com/tegnike/items/bcdcee0320e11a928d46)参照