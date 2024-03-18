### ファイルを一括でリネームする

``` sh
for i in `ls /home/data/data_*.csv`; do cp -a $i `echo $i | sed “s/beforetxt/aftertxt/g”`; done
```

### 直近3分に更新されたファイルの一覧を取得する

``` sh
find . -type f -mmin -3
```

### 直前のコマンドの返り値を取得して表示

``` sh
echo $?
```


### ファイルを指定行数で分割する

``` sh
split -l [分割する行数] [分割するファイル] [分割後ファイルのプレフィックス]
```

### 正規表現を無視してファイル内検索を行う

fgrepコマンドを使用する。

### 一括リネーム（サブディレクトリ内のファイルも対象）

``` sh
for i in `tree -if --charset=C /home/user/ | grep .csv`; do echo ----- $i -----; rename before_text after_text $i; done 
```
> -i ... 階層構造をなくす / -f ... フルパスで表示する / --charset=C ... 罫線の文字化けを回避する

### 文字コードの置換

#### SHIFT-JIS → UTF-8
``` sh
iconv -f cp932 -t utf-8 data_sjis.csv -o data.csv
```

#### UTF-8　→　SHIFT-JIS 
``` sh
iconv -f utf-8 -t cp932 data.csv -o data_sjis.csv
```