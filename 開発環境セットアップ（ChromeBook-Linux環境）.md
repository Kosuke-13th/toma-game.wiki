# 開発環境セットアップ手順(Chromebook版)

## 概要
このゲームは Phaser (JavaScript) で作成されたブラウザゲームです。開発は Chromebook + Linux開発環境(Crostini) + VS Code の環境で行います。

## 前提条件
- Chromebook(Linux開発環境が使える機種であること)
- 管理者権限のあるGoogleアカウントでログインしていること(学校配布の端末は制限がかかっている場合があるので要確認)

## 1. Linux開発環境を有効にする(初回のみ)
1. 右下の時計をクリックし、歯車アイコン(設定)を開く
2. 「ChromeOSについて」→「デベロッパー」→「Linux開発環境」を選び、「オン」にする
3. ユーザー名とディスクサイズを設定する(ディスクサイズの目安は10GB以上、余裕があれば20GB程度)
4. セットアップが完了すると、自動的にLinuxのターミナル画面が開く

## 2. VS Codeをインストールする(初回のみ)
1. 開いたLinuxターミナルで、以下を実行してパッケージを最新化する
   ```
   sudo apt update
   sudo apt-get install -y gnome-keyring
   ```
2. ブラウザで https://code.visualstudio.com/download を開く
3. 自分のChromebookのチップに合ったdebファイルをダウンロードする
   - Intel/AMD製Chromebookの場合:「.deb」(x64)
   - ARMチップ搭載Chromebookの場合:「.deb」(Arm64)
   - ※チップの種類は「設定 → デバイス情報」で確認可能
4. ダウンロードした `.deb` ファイルを「ファイル」アプリで探し、ダブルクリックしてインストールする
5. インストール完了後、ランチャー(丸いアイコン)から「Visual Studio Code」を起動できるようになる

## 3. 共同作業者(コラボレーター)の招待
クローンやプッシュ(変更の反映)をしてもらうには、事前にGitHubのリポジトリへ招待しておく必要があります。

1. GitHubのリポジトリページを開く
2. 「Settings」→「Collaborators」を開く
3. 招待したい人のGitHubアカウント名(またはメールアドレス)を入力して招待する
4. 招待された側は、届いたメールまたはGitHubの通知から招待を承認する

## 4. リポジトリをクローンする
1. Gitがインストールされているか確認する
   ```
   git --version
   ```
   「command not found」と表示された場合は以下でインストールする
   ```
   sudo apt update
   sudo apt install -y git
   ```
2. GitHubのリポジトリページで緑色の「Code」ボタンをクリックし、「HTTPS」タブのURLをコピーする(例: `https://github.com/ユーザー名/toma-game.git`)
3. Linuxのターミナルで、プロジェクトを置きたい場所に移動する
   ```
   cd ~
   ```
4. クローンを実行する(URLは手順2でコピーしたものに置き換える)
   ```
   git clone https://github.com/ユーザー名/toma-game.git
   ```
5. ユーザー名とパスワードの入力を求められたら、パスワード欄には**GitHubのパスワードではなく「個人アクセストークン(Personal Access Token)」**を入力する
   - GitHubの「Settings → Developer settings → Personal access tokens」から発行できる
   - 各自、自分のGitHubアカウントでトークンを発行する
6. クローン完了後、フォルダに移動して中身を確認する
   ```
   cd toma-game
   ls
   ```
   `index.html` や `game.js` が表示されていればOK

## 5. VS Codeでプロジェクトを開く
1. ランチャーから「ターミナル」を開く(Linuxのターミナル)
2. プロジェクトフォルダに移動する
   ```
   cd ~/toma-game
   ```
3. VS Codeを起動する
   ```
   code .
   ```

セットアップはここまでです。実装を始めた後の動作確認手順は「動作確認手順.md」を参照してください。
