# Progate

## 用語
* テーブル
* カラム
* レコード

<br/>

## FROM
テーブルを指定する

<br/>

## SELECT
カラムを指定する
```
select col from table
```

<br/>

## 複数指定
コンマで区切る。またはアスタリスクで全部を指す

<br/>

## WHERE
特定のレコードの抽出
```
where col = "value"
```
ほかにもイコールのとこに比較演算子を用いることもできる。  
※比較演算子はクオートで囲むdate型でも使える。

<br/>

## LIKE
ワイルドカード＝'%'  
valを含むレコードの抽出は
```
where col like '%val%'
```

<br/>

## NOT
```
where not col = "val"
where not col like "%val%"
```

<br/>

## NULL
```
where col is null
where col is not null
```
`=`が使えないところ注意。小文字でもいい。

<br/>

## AND/OR
```
where col1 = "val1" and col2 = "val2"
where col1 = "val1" or col2 = "val2"
```

<br/>

## ORDER BY
whereの後に記述。
```
order by col asc   # 小→大
order by col desc  # 大→小
```

<br/>

## LIMIT
クエリの末尾に記述
```
limit 5
```
取得する個数を５個に制限

<br/>
<br/>
<br/>


# MySQL

## mysqlに入る
パスワード付きで入る方法
```
mysql -u [username] -p [ENTER]
[パスワード入力]
```

<br/>

## DB一覧
```
show-databases
```

<br/>

## DB利用/選択
```
use [db name]
```

<br/>

## DBのテーブル一覧
```
show tables
```

<br/>

## テーブルの内容全表示
```
desc [table name]
```