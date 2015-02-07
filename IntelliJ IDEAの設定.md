使うエディタは好きなものでいいですが、IntelliJ IDEAを使う場合の設定について説明します。

## プロジェクトの作成

IntelliJ IDEAでプロジェクトを作成します。

- Weblcome画面が出る場合

	以下の画面で`Create New Project`を選択します。
	
	![](https://www.evernote.com/shard/s15/sh/7468c6ba-b20e-4ff5-8e14-11e1eeb81200/076daab63ec4d0893635496578b43389/deep/0/Welcome-to-IntelliJ-IDEA.png)

- Welcome画面が出ない場合

	`File -> New Project...`を選択します。

今回はクライアント開発のみなので、`Static Web -> Static Web`を選択します。

![](https://www.evernote.com/shard/s15/sh/c96c77aa-bb15-4f1f-865e-e1c1f9cf5847/845293086e7e0024411f1d96a04f55e3/deep/0/New-Project.png)

先ほどSencha Cmdで作成したプロジェクトのパスを選択して、`Finish`ボタンをクリックするとプロジェクトが作成されます。

![](https://www.evernote.com/shard/s15/sh/70f8e2f0-7204-43d3-8d4e-02d22487f440/82c02c5251745aab8ca265c9a58d0952/deep/0/New-Project.png)

## プロジェクトの設定

### 不要なディレクトリをインデックス対象から外す

IntelliJ IDEAではプロジェクト内にあるソースファイルを解析して、自動でクラスやメソッドを補完したりジャンプできるようになります。
ExtJSのSDK内にはミニファイされたソースファイルや、アプリケーションでは使用しないSencha Cmd用のソースファイルなどが含まれているため、余計なクラスやメソッドが補完対象に出てきてしまい煩わしいので対象外にします。

`File -> Project Structure`を選択して、Project Structureウィンドウを表示し、`Modules`を選択します。
この画面でインデックス対象から外すディレクトリを選択できます。
ディレクトリを選択して、`Excluded`ボタンを選択すると下記画面のように選択したディレクトリが対象外に設定できます。

![](https://www.evernote.com/shard/s15/sh/d0c58428-8c8f-4096-bd89-03d185d04d59/041b33ef757dc2eb52db0e7fa810d230/deep/0/Project-Structure.png)

ExtJSの場合は以下のディレクトリを除外対象にします。

- ext/build
- ext/cmd
- ext/licenses
- ext/overrides

## ExtJSをライブラリとして登録する

ExtJSをライブラリとして登録して、補完やソースジャンプをより正確にします。
Project Structureウィンドウから`Libraries`を選択して、`＋ -> JavaScript`を選択します。

![](https://www.evernote.com/shard/s15/sh/106754fa-356a-4236-bc35-138f3b69a833/5532261f419a2d606d88c82beb533208/deep/0/Project-Structure-と-ToDoMVC------Workspace-wiz-handson-ToDoMVC-ToDoMVC-.png)

プロジェクト内にあるExtJSSDK内の、`src`と`packages`ディレクトリを選択します。

![](https://www.evernote.com/shard/s15/sh/4c813587-d745-4b3c-82a8-fe32bc8f8b2e/25c8b94ea9937420b8e16bc7b4e81b79/deep/0/Select-Library-Files.png)

OKボタンをクリックします。

![](https://www.evernote.com/shard/s15/sh/b7d7a73f-8446-4d08-9fd9-870a8dc1b696/00a009d3c0e9a6d1edb9a2f5c90ae523/deep/0/Detected-Roots.png)

追加したライブラリをプロジェクト内で利用するかを聞かれるので、OKボタンをクリックします。

![](https://www.evernote.com/shard/s15/sh/0f020a25-ad6a-497c-b76e-5d29d24e0c81/bfad3125e19eada066101e91cd827896/deep/0/Choose-Modules.png)

これでライブラリが登録されました。
名前が`Action`とソースファイルのファイル名になっていて分かりにくいので、`ExtJS5.1`と変更します。

![](https://www.evernote.com/shard/s15/sh/0f020a25-ad6a-497c-b76e-5d29d24e0c81/bfad3125e19eada066101e91cd827896/deep/0/Choose-Modules.png)

最後にOKボタンを押してプロジェクトの設定を保存します。

![](https://www.evernote.com/shard/s15/sh/59e8f232-3d01-4eff-9a76-3e6224ab1eb6/c18dcbaa6e0d8f57215291cf76a16a3b/deep/0/Project-Structure.png)

ここまででOKかと思いきや、JavaScriptライブラリの場合はどのディレクトリで、プロジェクトで登録したライブラリを使うかを設定する必要があります。

`Preferences...`からPreferencesウィンドウを表示して、`Languages & Frameworks -> JavaScript -> Libraries`を選択すると、以下の画面が表示されます。

![](https://www.evernote.com/shard/s15/sh/6c58c9fb-a5b5-4d51-ade2-64ce33d43899/cc018f62e60bea612893246eb7de9a92/deep/0/Preferences.png)

ExtJS5.1のEnabledにチェックしてOKボタンをクリックします。

![](https://www.evernote.com/shard/s15/sh/758a8af0-cef9-45db-809f-fe2cc5d74a2d/19329d9ecf20d252e68b13f4e1442d71/deep/0/Preferences.png)
