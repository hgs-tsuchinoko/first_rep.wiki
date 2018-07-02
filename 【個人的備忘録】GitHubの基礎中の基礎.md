# GitHubで初めてプッシュを行い自分の出したコードがGitHubで閲覧できるまで
コマンドプロンプトを例とする

1. gitの初期化
```bat
rem このコマンドでgitを初期化する  
git init
```  
これにより現在のディレクトリに`.git`の隠しディレクトリ構造が生成される。
<br>  
<br>  
2. gitのインデックスファイルを追加
```bat
rem このコマンドでgitのインデックスにファイルを追加する
git add "ファイル名"
```
これにより`add`したファイルが __追加__ される。
<br>  
<br>  
3. gitの変更結果を __ローカルリポジトリ__ に結果の吟味を行う（コミットする）
```bat
rem このコマンドでコミットを行う この時 -m "コメント" でコミットの際のコメントを付けることができる
git commit -m "コメント"
```
これにより追加・変更・削除されたないようがリポジトリに記録される
<br>  
<br>  
> 【重要】
> 初めてのコミットを行うと以下の出力結果が返される。
```
?:>git commit -m "ユーザー情報を設定していない場合"
*** Please tell me who you are.

 Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got '"ユーザー名"@"コンピュータ名".(none)')
```
> この出力が出た場合「GitHub上でのユーザー情報が登録されていない」のようなエラーが出力されます。
<br>  

> そのような場合には
```bat
rem 2つのコマンドを入力してユーザー情報を設定します
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```
> を入力すればよい。
<br>  
<br>  
4. リモートリポジトリの情報を追加する
```bat
rem このコマンドでgitにリモートリポジトリ（下の例のリモートリポジトリ先はGitHub）情報を追加する
git remote add origin https://github.com/hgs-tsuchinoko/"リポジトリ名".git
```
<br>  
<br>  
5. __ローカルリポジトリ__を先入れ（プッシュ）してリモートリポジトリへ反映させる
```bat
rem このコマンドでリモートリポジトリに反映させることができます（ユーザー名とパスワードを要求される）
git push -u origin master
```
これで__リモートリポジトリ__に反映することができます。<br>
この時にユーザー名（または登録されたメールアドレス）とパスワードを入力する必要があります。<br>
そのときの入力フォームではGUIインターフェースでの入力が求められます。そこでログインに失敗する（例外処理が発生した時など）には<br>
CUI（コマンドプロンプト）での入力になります。<br>

以上です。
<br>  
<br>  
【追伸】
```cmd
rem このコマンドでリポジトリに対してファイルの追加が記録されているかどうかを確認します
git status
```
<br>  
<br>  