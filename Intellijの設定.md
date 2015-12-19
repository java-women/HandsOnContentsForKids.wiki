# Topics
#### [・メモリサイズを増やしたい ](#setting_1)
#### [・ファイルのエンコードをUTF-8にしたい ](#setting_2)
#### [・ファイルの改行コードをLFにしたい ](#setting_3)
#### [・ファイルの行番号を表示したい ](#setting_4)
#### [・ファイルのインデントをスペース４文字にしたい ](#setting_5)
#### [・スペースやタブを表示したい ](#setting_6)
#### [・GitHubを使えるようにしたい ](#setting_7)

# 環境
IntelliJ IDEA 15

# Details
<a name ="setting_1">
### ・メモリサイズを増やしたい

${Intellijのインストールディレクトリ}\bin\idea64.exe.vmoptions

※32bit版の場合はidea.exe.vmoptions
```
-Xms128m
-Xmx750m
-XX:MaxPermSize=350m
-XX:ReservedCodeCacheSize=240m
-XX:+UseConcMarkSweepGC
-XX:SoftRefLRUPolicyMSPerMB=50
-ea
-Dsun.io.useCanonCaches=false
-Djava.net.preferIPv4Stack=true
-XX:+HeapDumpOnOutOfMemoryError
-XX:-OmitStackTraceInFastThrow
```
XmsとXmxを適当なサイズに変更する。

Xms：Java ヒープの初期サイズと最小サイズ
Xmx：Java ヒープの最大サイズ

<a name ="setting_2">
### ・ファイルのエンコードをUTF-8にしたい

1. File -> Settings で設定画面を開く
2. Editor -> File Encodings を選択する
3. 「IDE Encoding」「Project Encoding」を"UTF-8"に変更して「OK」ボタンをクリックする

<a name ="setting_3">
### ・ファイルの改行コードをLFにしたい

1. File -> Settings で設定画面を開く
2. Editor -> Code Style を選択する
3. 「Line separator(for new files)」を"Unix and OS X (\n)"に変更して「OK」ボタンをクリックする

<a name ="setting_4">
### ・ファイルの行番号を表示したい

1. File -> Settings で設定画面を開く
2. Editor -> General -> Appearance を選択する
3. 「Show line numbers」にチェックを入れて「OK」ボタンをクリックする

<a name ="setting_5">
### ・ファイルのインデントをスペース４文字にしたい

1. File -> Settings で設定画面を開く
2. Editor -> Code Style -> Java を選択する
3. 「Use tab character」のチェックを外す
4. 「Indent」を"4"に変更して「OK」ボタンをクリックする
※変更したいファイルの種類毎に実施してください

<a name ="setting_6">
### ・スペースやタブを表示したい

1. File -> Settings で設定画面を開く
2. Editor -> General -> Appearance を選択する
3. 「Show whitespaces」にチェックを入れて「OK」ボタンをクリックする

<a name ="setting_7">
### ・GitHubを使えるようにしたい

1. Gitをインストールする
https://git-scm.com/download/
2. File -> Settings で設定画面を開く
2. Version Control -> Git を選択する
3. 「Path to Git executable」に"${Gitインストールディレクトリ}\bin\git.exe"を設定する
4. 「Test」ボタンをクリックして「Git executed successfully」が表示されGitが使用できることを確認する
5. Version Control -> GitHub を選択する
6. 「Host」に"github.com"、「Login」「Password」に自分のアカウントを設定する
7. 「Test」ボタンをクリックして「Success」が表示されGitHubが使用できることを確認する
