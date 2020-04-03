## このwikiは？
gitコマンドやgithubの機能などについて、マスターと私が情報を共有する場所。  
なんか新しいコマンド使ってみたり、便利な機能があったら共有するための場所。  
勝手に追加なり編集なりしちゃってくださいｗ

<br/>

## git add
```
git add [file]
```
でfileをステージングできる。  
ステージされたファイルは次のコミットで変更が保存され、pushでリモートに反映される。  
逆に変更してもステージングされてないファイルはリモートに反映されない。

## git status
ステージング状況などが見れる。  
コミットすると消える。

## git commit
```
git commit
git commit -m "commit message"
```
ローカルのgitリポジトリに変更を保存する。  
変更履歴とかは`git log`で見れて、前のコミットに戻れたりとかでタイムスリップできる。

## git diff
```
git diff HEAD master
git diff [commit id1] [commit id2]
```
など、いろんなファイルの差分が確認できる。  
また、別ブランチ間の特定のファイルについての差分を見たいときは以下のコマンド。
```
git diff branch1..branch2 -- file
```

## git rebase
```
git rebase -i HEAD~2
```
例えばある機能が完成してコミットしたけど、タイポに気づいて直してまたコミットとかすると、  
ログとかが荒れるから**コミットを前のコミットに結合したりとかできる。**  
ただ、これをした後リモートにpushするときは`-f`で強制しないとエラーになる。

## git reset
```
git reset --hard [commit id]
```
**過去のコミットや未来のコミットの内容にする**ことができる。  
コミットのIDは`git log`で確認するが、そのコミットよりも過去のコミットしか表示されないので、  
未来のコミットに行きたいときは`git reflog`をして確かめる。

また、以下のコマンドで間違えてaddしてしまったファイルを、  
ステージから外すことができる。
```
git reset HEAD [file]
```

## git pull
```
git pull [remote-repo-name] [branch-name]
```
**指定したブランチの内容をローカルにマージ。**  
`git fetch`とかもあるが、`pull`は`fetch+merge`と等価。

## git commit --amend
コミットメッセージを変更することができる。

<br/>

***

<br/>

## issue

#### Label
issueを分類するためにラベルを作って貼れる。

#### MileStone
〜日にリリースしたいのでそれまでにこのissueを終了させるなど、  
日程を管理するやつだと思う。(←使ったことないw)

#### Assign
誰のタスクかをここで指定できる。

## network
issueとかCodeとかのタブが並んでるとこでInsightsを押す。  
その後"Network"をクリックすると、マージ状況とかコミット状況のグラフが見れる。

## githubショートカット
github上で`?`キーを押せばgithubで使えるショートカットが見れるｗ

## githubのmarkdown
githubで使えるmarkdownはちょっと拡張されてて、例えば
```
* [ ] item1
* [x] item2
```
で以下のチェックボックスが作れるなどがある。
* [ ] item1
* [x] item2

他には、コードブロックの３連バッククオートの後ろに言語名を付与することで、シンタックスハイライトが掛かるとか。
~~~
```js
let hoge = "hoge";
function doSomething(arg) {return arg + 10;}
```
~~~
```js
let hoge = "hoge";
function doSomething(arg) {return arg + 10;}
```

## gist
なんか適当に書いたコードとかをためておける場所。  
長いエラーログとか、ちょっとしたコードを共有したいときにgistに載っけて共有すると、  
行指定でコメントできたりとかして便利。