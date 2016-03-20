# Gradleをインストールする
http://gradle.org/gradle-download/

※Windowsの場合はJAVA_HOMEのパス設定に注意…orz
[Gradleのインストールでパスの設定にコケた原因はこれだった](http://qiita.com/toon258/items/6c85d6a7183f715482bd)

# ローカルブランチにソースを落とす

 * 今は最新ソースがmaster未マージのため、リモートリポジトリから

`git checkout -b <new branch> origin/feature/project-maintenance`

#IntelliJでプロジェクトを開く
* ツールバーからFile→Open
* Githubルート/ブランチのルート(HandsOnContentsForKids)/プロジェクトルート(JavajoTeachingForKids)を選択
* Gradleの設定を聞かれるけど、ここでは設定変更せずOK

#Gradleの設定を確認
* ツールバーからFile→Settings
* Build,Execution…→Gradle
下記の添付画像の設定と見比べる
https://trello.com/c/TqEW5Csm/71--

※私のマシンではGradleの子メニューのRunnerが表示されませんでした…設定不足？

#Bootする
* ツールバーからView→ToolWindows→Terminalで、IDEにコンソールが開く
* gradlew bootRun
> Tomcat started on port(s): 8080 (http)
> Building 80% > :bootRun

と表示されたら、Boot完了

※Build.gradleを右クリック→Run Build(1)だと立ち上がりませんでした。

【追記】
* ツールバーからView→ToolWindows→Gradleで、Gradle Taskが開く。
* Gradle TaskからTasks→application→bootRunをダブルクリックする。
 * ※Debugで起動したい場合は右クリックでDebugをクリックする。

#ローカルホストにアクセス
* Webブラウザからhttp://localhost:18081/にアクセス

【追記】
http://localhost:8080/よりセキュリティの都合上、変更
※http://localhost:8080/loginに飛ばされてユーザー名とパスワードの入力エリアが表示される？

【追記】
Basic認証を設定しているため、ユーザ名とパスワードの入力を求められます。
ユーザ名とパスワードは別途問合わせてください。

## えりこさんへ
~~途中までは環境構築できたのですが、トップページに行けないです。。~~
~~何か足りなさそうでしたら、教えてくださいー！~~