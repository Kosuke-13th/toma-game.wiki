<html>
<body>
<h3>～ゲームプログラミング入門～</h3>
<hr>
<h2>目次</h2>
<ol>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#1-%E3%82%B2%E3%83%BC%E3%83%A0%E3%81%8C%E5%8B%95%E3%81%8F%E4%BB%95%E7%B5%84%E3%81%BF--preload--create--update-%E3%81%AE3%E3%81%A4%E3%81%AE%E9%96%A2%E6%95%B0">ゲームが動く仕組み</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#2-scene%E3%81%A8%E3%81%AF%E4%BD%95%E3%81%8B--%E5%A0%B4%E9%9D%A2%E3%81%94%E3%81%A8%E3%81%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E5%88%86%E3%81%91%E3%82%8B%E6%96%B9%E6%B3%95">Sceneとは何か</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#3-%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E3%81%AE%E8%A1%A8%E7%A4%BA%E6%96%B9%E6%B3%95--%E7%94%BB%E5%83%8F%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88%E3%81%A8%E5%9B%B3%E5%BD%A2%E3%81%A7%E4%BB%A3%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88">キャラクターの表示方法</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#4-%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99--%E7%89%A9%E7%90%86%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3arcade-physics%E3%81%AE%E5%9F%BA%E6%9C%AC">キャラクターを動かす</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#5-%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A8%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89%E3%81%AE%E5%85%A5%E5%8A%9B--%E3%83%9C%E3%82%BF%E3%83%B3%E3%81%8C%E6%8A%BC%E3%81%95%E3%82%8C%E3%81%9F%E3%81%93%E3%81%A8%E3%82%92%E6%A4%9C%E7%9F%A5%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95">キーボードとゲームパッドの入力</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#6-%E3%82%AB%E3%83%A1%E3%83%A9%E3%82%92%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E3%81%AB%E8%BF%BD%E3%82%8F%E3%81%9B%E3%82%8B--%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%82%92%E7%94%BB%E9%9D%A2%E3%81%AE%E4%B8%AD%E5%BF%83%E3%81%AB%E6%98%A0%E3%81%97%E7%B6%9A%E3%81%91%E3%82%8B">カメラをキャラクターに追わせる</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#7-%E6%84%9F%E6%9F%93%E8%80%85%E3%82%92%E5%A4%A7%E9%87%8F%E3%81%AB%E7%AE%A1%E7%90%86%E3%81%99%E3%82%8B--%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97physicsaddgroup%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9">感染者を大量に管理する</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#8-%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E5%90%8C%E5%A3%AB%E3%81%8C%E3%81%B6%E3%81%A4%E3%81%8B%E3%81%A3%E3%81%9F%E3%81%A8%E3%81%8D--overlap%E3%81%A8collider%E3%81%AE%E9%81%95%E3%81%84">キャラクター同士がぶつかったとき</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#9-%E3%83%9E%E3%83%83%E3%83%97%E3%82%92%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%82%80--tiled%E3%81%AEjson%E3%82%92phaser-3%E3%81%A7%E4%BD%BF%E3%81%86%E6%96%B9%E6%B3%95">マップを読み込む</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#10-%E5%A0%B4%E9%9D%A2%E3%82%92%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88%E3%82%8B%E3%81%A8%E3%81%8D%E3%81%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E6%B8%A1%E3%81%99--scene%E3%82%92%E3%81%BE%E3%81%9F%E3%81%84%E3%81%A7%E6%83%85%E5%A0%B1%E3%82%92%E5%BC%95%E3%81%8D%E7%B6%99%E3%81%90">場面を切り替えるときにデータを渡す</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#11-%E6%99%82%E9%96%93%E3%81%A7%E4%BD%95%E3%81%8B%E3%82%92%E8%B5%B7%E3%81%93%E3%81%99--%E3%82%BF%E3%82%A4%E3%83%9E%E3%83%BC%E3%81%A8%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%83%80%E3%82%A6%E3%83%B3%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9">時間で何かを起こす</a></li>
<li><a href="https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#12-%E3%81%86%E3%81%BE%E3%81%8F%E5%8B%95%E3%81%8B%E3%81%AA%E3%81%84%E3%81%A8%E3%81%8D%E3%81%AE%E8%AA%BF%E3%81%B9%E6%96%B9--%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E3%81%AE%E3%82%B3%E3%83%84">うまく動かないときの調べ方</a></li>
</ol>
<hr>
<h2>1. ゲームが動く仕組み ― <code>preload</code> / <code>create</code> / <code>update</code> の3つの関数</h2>
<p>Phaser 3のゲームは、必ず<strong>3つの関数</strong>を順番に動かすことで成り立っています。</p>
<p>料理に例えると分かりやすいです。</p>

関数 | 料理で例えると | やること
-- | -- | --
preload() | 材料を冷蔵庫から出す | 画像・音声・マップを読み込む
create() | 材料を鍋に入れて準備する | キャラクターを配置・設定する
update() | 火加減を毎秒調整する | キー入力・移動・当たり判定を処理する


<p><strong>デバッグの基本的な考え方</strong></p>
<p>「どこまでは動いているか」を<code>console.log</code>で一つずつ確認していくのが一番の近道です。エラーメッセージが出たらまずコンソールを見る習慣をつけましょう。</p></body></html><!--EndFragment-->
</body>
</html># Phaser 3 JavaScript 記述ガイド
### ～中学生でもわかるゲームプログラミング入門～

---

## 目次

1. [[ゲームが動く仕組み](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#1-%E3%82%B2%E3%83%BC%E3%83%A0%E3%81%8C%E5%8B%95%E3%81%8F%E4%BB%95%E7%B5%84%E3%81%BF--preload--create--update-%E3%81%AE3%E3%81%A4%E3%81%AE%E9%96%A2%E6%95%B0)](#1-ゲームが動く仕組み--preload--create--update-の3つの関数)
2. [[Sceneとは何か](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#2-scene%E3%81%A8%E3%81%AF%E4%BD%95%E3%81%8B--%E5%A0%B4%E9%9D%A2%E3%81%94%E3%81%A8%E3%81%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E5%88%86%E3%81%91%E3%82%8B%E6%96%B9%E6%B3%95)](#2-sceneとは何か--場面ごとにファイルを分ける方法)
3. [[キャラクターの表示方法](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#3-%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E3%81%AE%E8%A1%A8%E7%A4%BA%E6%96%B9%E6%B3%95--%E7%94%BB%E5%83%8F%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88%E3%81%A8%E5%9B%B3%E5%BD%A2%E3%81%A7%E4%BB%A3%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88)](#3-キャラクターの表示方法--画像を使う場合と図形で代用する場合)
4. [[キャラクターを動かす](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#4-%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99--%E7%89%A9%E7%90%86%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3arcade-physics%E3%81%AE%E5%9F%BA%E6%9C%AC)](#4-キャラクターを動かす--物理エンジンarcade-physicsの基本)
5. [[キーボードとゲームパッドの入力](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#5-%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A8%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89%E3%81%AE%E5%85%A5%E5%8A%9B--%E3%83%9C%E3%82%BF%E3%83%B3%E3%81%8C%E6%8A%BC%E3%81%95%E3%82%8C%E3%81%9F%E3%81%93%E3%81%A8%E3%82%92%E6%A4%9C%E7%9F%A5%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)](#5-キーボードとゲームパッドの入力--ボタンが押されたことを検知する方法)
6. [[カメラをキャラクターに追わせる](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#6-%E3%82%AB%E3%83%A1%E3%83%A9%E3%82%92%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E3%81%AB%E8%BF%BD%E3%82%8F%E3%81%9B%E3%82%8B--%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%82%92%E7%94%BB%E9%9D%A2%E3%81%AE%E4%B8%AD%E5%BF%83%E3%81%AB%E6%98%A0%E3%81%97%E7%B6%9A%E3%81%91%E3%82%8B)](#6-カメラをキャラクターに追わせる--プレイヤーを画面の中心に映し続ける)
7. [[感染者を大量に管理する](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#7-%E6%84%9F%E6%9F%93%E8%80%85%E3%82%92%E5%A4%A7%E9%87%8F%E3%81%AB%E7%AE%A1%E7%90%86%E3%81%99%E3%82%8B--%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97physicsaddgroup%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)](#7-感染者を大量に管理する--グループphysicsaddgroupの使い方)
8. [[キャラクター同士がぶつかったとき](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#8-%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E5%90%8C%E5%A3%AB%E3%81%8C%E3%81%B6%E3%81%A4%E3%81%8B%E3%81%A3%E3%81%9F%E3%81%A8%E3%81%8D--overlap%E3%81%A8collider%E3%81%AE%E9%81%95%E3%81%84)](#8-キャラクター同士がぶつかったとき--overlapとcolliderの違い)
9. [[マップを読み込む](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#9-%E3%83%9E%E3%83%83%E3%83%97%E3%82%92%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%82%80--tiled%E3%81%AEjson%E3%82%92phaser-3%E3%81%A7%E4%BD%BF%E3%81%86%E6%96%B9%E6%B3%95)](#9-マップを読み込む--tiledのjsonをphaser-3で使う方法)
10. [[場面を切り替えるときにデータを渡す](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#10-%E5%A0%B4%E9%9D%A2%E3%82%92%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88%E3%82%8B%E3%81%A8%E3%81%8D%E3%81%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E6%B8%A1%E3%81%99--scene%E3%82%92%E3%81%BE%E3%81%9F%E3%81%84%E3%81%A7%E6%83%85%E5%A0%B1%E3%82%92%E5%BC%95%E3%81%8D%E7%B6%99%E3%81%90)](#10-場面を切り替えるときにデータを渡す--sceneをまたいで情報を引き継ぐ)
11. [[時間で何かを起こす](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#11-%E6%99%82%E9%96%93%E3%81%A7%E4%BD%95%E3%81%8B%E3%82%92%E8%B5%B7%E3%81%93%E3%81%99--%E3%82%BF%E3%82%A4%E3%83%9E%E3%83%BC%E3%81%A8%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%83%80%E3%82%A6%E3%83%B3%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)](#11-時間で何かを起こす--タイマーとカウントダウンの作り方)
12. [[うまく動かないときの調べ方](https://claude.ai/chat/f51dcc77-2c55-4b47-98d9-b29f1bf593b4#12-%E3%81%86%E3%81%BE%E3%81%8F%E5%8B%95%E3%81%8B%E3%81%AA%E3%81%84%E3%81%A8%E3%81%8D%E3%81%AE%E8%AA%BF%E3%81%B9%E6%96%B9--%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E3%81%AE%E3%82%B3%E3%83%84)](#12-うまく動かないときの調べ方--デバッグのコツ)

---

## 1. ゲームが動く仕組み ― `preload` / `create` / `update` の3つの関数

Phaser 3のゲームは、必ず**3つの関数**を順番に動かすことで成り立っています。

料理に例えると分かりやすいです。

| 関数 | 料理で例えると | やること |
|---|---|---|
| `preload()` | 材料を冷蔵庫から出す | 画像・音声・マップを読み込む |
| `create()` | 材料を鍋に入れて準備する | キャラクターを配置・設定する |
| `update()` | 火加減を毎秒調整する | キー入力・移動・当たり判定を処理する |

```javascript
function preload() {
  // ゲームが始まる前に1回だけ実行される
  // 「この画像を使いますよ」と先に宣言しておく場所
  this.load.image('player', 'assets/images/player.png');
  //               ↑名前      ↑ファイルの場所
}

function create() {
  // preloadが終わったら1回だけ実行される
  // キャラクターをゲーム画面に置く場所
  this.player = this.physics.add.sprite(400, 300, 'player');
  //                                    ↑X座標 ↑Y座標  ↑preloadでつけた名前
}

function update() {
  // 1秒間に約60回、ずっと繰り返し実行される
  // 「今キーが押されているか？」を毎フレーム確認する場所
  if (this.cursors.left.isDown) {
    this.player.body.setVelocityX(-200); // 左に動く
  }
}
```

**よくある失敗**

`preload()`で読み込んでいない画像を`create()`で使おうとするとエラーになります。「材料を出し忘れたまま料理しようとした」状態です。必ず`preload()`で先に宣言しましょう。

---

## 2. Sceneとは何か ― 場面ごとにファイルを分ける方法

Sceneとは、ゲームの**場面**のことです。

映画で例えると、タイトル画面・ゲーム本編・ゲームオーバー画面はそれぞれ別の「シーン（場面）」です。Phaser 3ではこれをファイルごとに分けて管理します。

```javascript
// TitleScene.js ― タイトル画面
export default class TitleScene extends Phaser.Scene {
  constructor() {
    super({ key: 'TitleScene' }); // このSceneの名前を決める
  }

  create() {
    this.add.text(300, 250, 'ゲームスタート', { fontSize: '32px', fill: '#ffffff' });

    // クリックしたらGameSceneに移動する
    this.input.on('pointerdown', () => {
      this.scene.start('GameScene'); // ← Scene名で呼び出す
    });
  }
}
```

```javascript
// game.js ― 全Sceneをここで登録する
import TitleScene from './scenes/TitleScene.js';
import GameScene  from './scenes/GameScene.js';

const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 600,
  scene: [TitleScene, GameScene] // ← 使うSceneをまとめて登録
};

const game = new Phaser.Game(config);
```

**ポイント**

- `super({ key: 'Scene名' })`で名前をつける
- `this.scene.start('Scene名')`で別の場面に切り替える
- `game.js`に全Sceneを登録しないと動かない

---

## 3. キャラクターの表示方法 ― 画像を使う場合と図形で代用する場合

キャラクターの表示方法は2種類あります。開発の序盤は図形で動作確認して、後から画像に差し替えるのがおすすめです。

**図形で表示する（開発序盤向け）**

```javascript
create() {
  // 青い四角形でプレイヤーを表示する
  this.player = this.add.rectangle(400, 300, 32, 32, 0x0000ff);
  //                                ↑X  ↑Y  ↑幅 ↑高さ ↑色(16進数)
  this.physics.add.existing(this.player); // 物理エンジンを適用する
}
```

**画像で表示する（本番向け）**

```javascript
preload() {
  this.load.image('player', 'assets/images/player.png');
}

create() {
  // 画像でプレイヤーを表示する
  this.player = this.physics.add.sprite(400, 300, 'player');
}
```

| 方法 | メリット | デメリット |
|---|---|---|
| 図形 | 画像ファイルが不要・すぐ動く | 見た目が地味 |
| 画像（sprite） | 見た目が本格的 | 画像ファイルが必要 |

---

## 4. キャラクターを動かす ― 物理エンジン（Arcade Physics）の基本

Phaser 3には**物理エンジン**が内蔵されています。これを使うと「速度」「重力」「衝突」を自動で計算してくれます。

```javascript
const config = {
  physics: {
    default: 'arcade',       // Arcade物理エンジンを使う
    arcade: { debug: false } // trueにすると当たり判定が見える（開発時に便利）
  }
};
```

```javascript
create() {
  this.player = this.physics.add.sprite(400, 300, 'player');

  // 画面の端で止まるようにする
  this.player.body.setCollideWorldBounds(true);

  // カーソルキーを登録する
  this.cursors = this.input.keyboard.createCursorKeys();
}

update() {
  // 毎フレーム速度をリセットする（これを忘れると止まらなくなる）
  this.player.body.setVelocity(0);

  if (this.cursors.left.isDown)  this.player.body.setVelocityX(-200);
  if (this.cursors.right.isDown) this.player.body.setVelocityX(200);
  if (this.cursors.up.isDown)    this.player.body.setVelocityY(-200);
  if (this.cursors.down.isDown)  this.player.body.setVelocityY(200);
}
```

**よくある失敗**

`update()`の最初に`setVelocity(0)`でリセットしないと、一度押したキーの速度がずっと残り続けて止まらなくなります。

---

## 5. キーボードとゲームパッドの入力 ― ボタンが押されたことを検知する方法

**キーボード入力**

```javascript
create() {
  // カーソルキー（矢印キー）をまとめて登録する
  this.cursors = this.input.keyboard.createCursorKeys();

  // WASDキーなど任意のキーを個別に登録する場合
  this.keyW = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.W);
  this.keyA = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.A);
}

update() {
  if (this.cursors.left.isDown)  { /* 左矢印が押されている */ }
  if (this.cursors.right.isDown) { /* 右矢印が押されている */ }
  if (this.keyW.isDown)          { /* Wキーが押されている */ }
}
```

**ゲームパッド入力**

```javascript
const config = {
  input: {
    gamepad: true // ゲームパッドを有効にする
  }
};
```

```javascript
update() {
  const pad = this.input.gamepad.getPad(0); // 1番目のコントローラー
  if (!pad) return; // コントローラーが繋がっていない場合はスキップ

  if (pad.left)  this.player.body.setVelocityX(-200);
  if (pad.right) this.player.body.setVelocityX(200);

  // ボタン（Xboxコントローラーの場合）
  // pad.A → Aボタン、pad.B → Bボタン
}
```

---

## 6. カメラをキャラクターに追わせる ― プレイヤーを画面の中心に映し続ける

マップがゲーム画面より大きい場合、カメラをプレイヤーに追従させる必要があります。

```javascript
create() {
  // マップのサイズを指定する（例：2400×1800のマップ）
  this.cameras.main.setBounds(0, 0, 2400, 1800);

  // プレイヤーをカメラが追いかける
  this.cameras.main.startFollow(this.player);

  // 追従の滑らかさを設定する（0〜1、小さいほど滑らか）
  this.cameras.main.setLerp(0.1, 0.1);
}
```

**複数プレイヤーの中心をカメラが追う場合**

```javascript
update() {
  // 3人の平均座標を計算する
  const avgX = (player1.x + player2.x + player3.x) / 3;
  const avgY = (player1.y + player2.y + player3.y) / 3;

  // カメラを平均座標に移動させる
  this.cameras.main.centerOn(avgX, avgY);
}
```

---

## 7. 感染者を大量に管理する ― グループ（`physics.add.group()`）の使い方

感染者を1体ずつ変数で管理すると大変です。**グループ**を使うと一括で管理できます。

```javascript
create() {
  // 感染者グループを作る
  this.enemies = this.physics.add.group();

  // 出現ポイントを定義する
  const spawnPoints = [
    { x: 100, y: 100, count: 3 },
    { x: 700, y: 200, count: 2 },
  ];

  // 出現ポイントごとに感染者を生成する
  spawnPoints.forEach(point => {
    for (let i = 0; i < point.count; i++) {
      const x = point.x + Phaser.Math.Between(-20, 20); // 少しばらつかせる
      const y = point.y + Phaser.Math.Between(-20, 20);
      const enemy = this.add.rectangle(x, y, 32, 32, 0x00ff00);
      this.physics.add.existing(enemy);
      this.enemies.add(enemy); // グループに追加する
    }
  });
}

update() {
  // グループ内の全感染者に対して処理する
  this.enemies.getChildren().forEach(enemy => {
    this.physics.moveToObject(enemy, this.player, 80); // プレイヤーに近づく
  });
}
```

---

## 8. キャラクター同士がぶつかったとき ― `overlap`と`collider`の違い

当たり判定には2種類あります。

| メソッド | 動き | 使う場面 |
|---|---|---|
| `collider` | ぶつかって**止まる** | 壁・床・障害物 |
| `overlap` | すり抜けながら**検知だけする** | 感染者に触れてダメージ・アイテム取得 |

```javascript
create() {
  // collider：壁にぶつかって止まる
  this.physics.add.collider(this.player, this.wallLayer);

  // overlap：感染者に触れたらダメージ（すり抜ける）
  this.physics.add.overlap(this.player, this.enemies, (player, enemy) => {
    // この中がぶつかったときに実行される
    player.infected = true; // 感染フラグを立てる
  });

  // overlap：アイテムに触れたら取得
  this.physics.add.overlap(this.player, this.items, (player, item) => {
    item.destroy(); // アイテムを消す
    this.itemCount += 1; // 取得数を増やす
  });
}
```

---

## 9. マップを読み込む ― TiledのJSONをPhaser 3で使う方法

Tiled（無料のマップエディタ）で作ったJSONファイルをPhaser 3で読み込みます。

```javascript
preload() {
  // タイルセット画像とマップJSONを読み込む
  this.load.image('tiles', 'assets/images/tileset.png');
  this.load.tilemapTiledJSON('map', 'assets/maps/floor3.json');
}

create() {
  // マップを生成する
  const map = this.make.tilemap({ key: 'map' });
  const tileset = map.addTilesetImage('tileset', 'tiles');
  //                                   ↑Tiled内での名前  ↑preloadでつけた名前

  // レイヤーを生成する（Tiledで設定したレイヤー名と合わせる）
  const floorLayer = map.createLayer('Floor', tileset); // 床
  const wallLayer  = map.createLayer('Walls', tileset); // 壁

  // 壁レイヤーに当たり判定をつける
  wallLayer.setCollisionByProperty({ collides: true });
  this.physics.add.collider(this.player, wallLayer);

  // カメラの範囲をマップ全体に合わせる
  this.cameras.main.setBounds(0, 0, map.widthInPixels, map.heightInPixels);
}
```

**Tiledでの準備**

壁のタイルに`collides: true`というプロパティをつけておくと、`setCollisionByProperty`で自動的に当たり判定が設定されます。

---

## 10. 場面を切り替えるときにデータを渡す ― Sceneをまたいで情報を引き継ぐ

階段でフロアを移動するとき、プレイヤーのHPやアイテムなどの情報を次のSceneに渡す必要があります。

```javascript
// Floor2Scene.js ― 2Fから3Fへの切り替え
this.physics.add.overlap(this.player, this.stairsUp, () => {
  this.scene.start('Floor3Scene', {
    // 次のSceneに渡したいデータをオブジェクトで渡す
    hp:    this.player.hp,
    items: this.player.items,
    x:     200, // 次のSceneでの出現X座標
    y:     500  // 次のSceneでの出現Y座標
  });
});
```

```javascript
// Floor3Scene.js ― 受け取る側
create(data) {
  // dataに前のSceneから渡されたデータが入っている
  this.player = this.physics.add.sprite(data.x, data.y, 'player');
  this.player.hp    = data.hp    ?? 100; // ??はdataがない場合のデフォルト値
  this.player.items = data.items ?? [];
}
```

---

## 11. 時間で何かを起こす ― タイマーとカウントダウンの作り方

**一定時間後に1回だけ実行する**

```javascript
create() {
  // 3秒後に感染者を出現させる
  this.time.delayedCall(3000, () => {
    this.spawnEnemy();
  });
}
```

**カウントダウンタイマー（準備フェーズの3分）**

```javascript
create() {
  this.timeLeft = 180; // 180秒 = 3分

  // 画面にタイマーを表示する
  this.timerText = this.add.text(16, 16, '残り時間: 3:00', {
    fontSize: '24px',
    fill: '#ffffff'
  });

  // 1秒ごとに実行されるタイマーを作る
  this.time.addEvent({
    delay: 1000,        // 1000ミリ秒 = 1秒
    repeat: -1,         // -1は無限に繰り返す
    callback: () => {
      this.timeLeft -= 1;

      // 分と秒に変換して表示する
      const minutes = Math.floor(this.timeLeft / 60);
      const seconds = this.timeLeft % 60;
      const secText = seconds < 10 ? '0' + seconds : seconds; // 1桁なら0を補完
      this.timerText.setText(`残り時間: ${minutes}:${secText}`);

      // 0になったら脱出フェーズへ移行する
      if (this.timeLeft <= 0) {
        this.scene.start('EscapePhaseScene');
      }
    }
  });
}
```

---

## 12. うまく動かないときの調べ方 ― デバッグのコツ

**当たり判定を可視化する**

```javascript
const config = {
  physics: {
    arcade: { debug: true } // 当たり判定の枠が表示される
  }
};
```

**コンソールに値を出力する**

```javascript
update() {
  // プレイヤーの座標を毎フレーム確認する
  console.log('X:', this.player.x, 'Y:', this.player.y);
}
```

ブラウザの**F12キー**を押してコンソールタブを開くと出力が見えます。

**よくあるエラーと原因**

| エラー | 原因 |
|---|---|
| `Cannot read properties of undefined` | `preload()`で読み込む前に使おうとしている |
| キャラクターが止まらない | `update()`で`setVelocity(0)`を忘れている |
| 当たり判定がずれる | スプライトの原点（アンカー）がデフォルトの中心になっている |
| Sceneが切り替わらない | `game.js`にSceneを登録し忘れている |

**デバッグの基本的な考え方**

「どこまでは動いているか」を`console.log`で一つずつ確認していくのが一番の近道です。エラーメッセージが出たらまずコンソールを見る習慣をつけましょう。