# Space Invaders (1979 Style)

1979年に流行った初期版のスペースインベーダーを再現したシンプルなブラウザゲームです。
外部ライブラリ不要、HTML/CSS/JavaScriptのみで動作します。

## 遊び方

- `←` `→` : 自機を左右に移動
- `SPACE` または `↑` : 弾を発射
- 敵を全滅させればクリア、自機が敵の弾に当たるとライフが減ります
- ライフが0になるとゲームオーバー

## パソコンでの動かし方

### 方法1: ファイルを直接開く(一番簡単)

1. このリポジトリをダウンロード(右上の「Code」→「Download ZIP」、または `git clone`)
2. 展開したフォルダ内の `index.html` をダブルクリックして開く
3. ブラウザでゲームが起動します

```bash
git clone https://github.com/【ユーザー名】/【リポジトリ名】.git
cd 【リポジトリ名】
open index.html   # Macの場合
# または index.html をダブルクリック(Windowsの場合)
```

### 方法2: GitHub Pagesで公開してブラウザからアクセス

1. GitHubでこのリポジトリの `Settings` を開く
2. 左メニューの `Pages` を選択
3. `Source` を `Deploy from a branch` にし、ブランチを `main`、フォルダを `/(root)` に設定して `Save`
4. 数分後、`https://【ユーザー名】.github.io/【リポジトリ名】/` でアクセス可能になります

### 方法3: ローカルサーバーで動かす(任意)

```bash
# Python3がインストールされている場合
python3 -m http.server 8000
# ブラウザで http://localhost:8000 を開く
```

## ファイル構成

```
.
├── index.html   # ゲーム本体(HTML/CSS/JS全て含む単一ファイル)
└── README.md
```
