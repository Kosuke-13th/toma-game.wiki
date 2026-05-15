## GitHubについて

<img width="713" height="1357" alt="GitHubってなに？" src="https://github.com/user-attachments/assets/4f447866-0571-4357-a9ef-70d5a751098b" />

## 基本の流れ
```
コードを書く
↓
git status（変更ファイルを確認する）
↓
git add ファイル名（対象ファイルを個別に選択する）
↓
git commit -m "何をしたか日本語で書く"
↓
git push origin 自分のブランチ名
↓
Pull Requestを出す
↓
Kou_13thがレビューする
↓
OKならmainブランチにマージされる
```
## git statusの使い方
必ずgit addの前にgit statusで変更ファイルを確認しましょう。

例：
$ git status
Changes not staged for commit:
  modified: src/scenes/GameScene.js
  modified: src/objects/Player.js

この場合、GameScene.jsだけをaddしたいときは：
$ git add src/scenes/GameScene.js

全ファイルを確認した上で全部addしたいときのみ：
$ git add .

## コミットメッセージの書き方
何をしたかを日本語で簡潔に書きます。

良い例：
- 「感染者の移動速度を調整した」
- 「数学教師NPCの会話を追加した」
- 「バリケードの当たり判定を修正した」

悪い例：
- 「修正」
- 「update」
- 「あああ」

## ブランチの命名ルール
feature/作業内容で統一します。

例：
- feature/enemy-move
- feature/npc-math-teacher
- feature/bus-escape

## Pull Requestの出し方
1. GitHubのリポジトリを開く
2. 「Pull requests」タブをクリック
3. 「New pull request」をクリック
4. 自分のブランチを選択
5. タイトルと説明を書いて「Create pull request」をクリック
6. Kou_13thのレビューを待つ