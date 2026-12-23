<h1 align="center">Gametrade Wrapper</h1>

<p align="center">
  <img alt="Python 3" src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white">
  <img alt="Unofficial" src="https://img.shields.io/badge/GameTrade-Unofficial-555555">
</p>

[ゲームトレード](https://gametrade.jp/) の出品へのいいね・いいね解除、メール認証、SMS 認証を扱う非公式の Python ラッパーです。

[インストール](#インストール) · [メイン機能](#メイン機能) · [プロフィール](#プロフィール) · [トラブルシューティング](#トラブルシューティング)

## インストール

`main.py` のあるフォルダーで次のコマンドを実行します。

```shell
python -m pip install tls-client beautifulsoup4
```

## メイン機能

`from main import Gametrade` で読み込み、`client = Gametrade()` で初期化します。`token` は自分のログインセッションの `remember_token` です。

| 操作 | 呼び出し | 入力内容 |
| --- | --- | --- |
| いいね | `client.favorite(token, url)` | 出品ページの URL |
| いいね解除 | `client.unfavorite(token, url)` | いいね済みの出品ページの URL |
| メール認証 | `client.verify_mail(verification_url)` | 確認メールに記載された認証 URL |
| SMS 認証 | `client.sms_verify(phone_number, token)` | 電話番号を文字列で渡し、実行中に届いた認証コードを端末に入力 |

SMS 認証の状態は `client.get_sms_verify_status(token)` で確認できます。

> [!IMPORTANT]
> `remember_token` は秘密情報です。コードに直接書き込まず、Issue やスクリーンショットにも含めないでください。

## プロフィール

<details>
<summary>プロフィールの取得例と戻り値を見る</summary>

以下を同じフォルダーの `example.py` に保存し、`python example.py` で実行してください。自分の有効なセッションの `remember_token` を入力します。入力中の文字は表示されません。トークンはコードに書き込んだり、他人と共有したりしないでください。

```python
from getpass import getpass
from main import Gametrade, Gametrade_exception

client = Gametrade()
token = getpass('remember_token: ')

try:
    profile = client.get_profile(token)
    print(f'{profile.nickname} さんの評価：合計 {profile.reviews.total:,} 件')
except Gametrade_exception as error:
    print(f'プロフィールを取得できませんでした：{error}')
```

### 取得できる情報

各メソッドは呼び出すたびに通信します。名前と評価の両方が必要なら、`get_profile` でまとめて取得すると通信が1回で済みます。

| 呼び出し | 戻り値 |
| --- | --- |
| `client.get_profile(token)` | `Profile`（`nickname` と `reviews`） |
| `client.get_nickname(token)` | ニックネーム（文字列） |
| `client.get_reviews(token)` | `Reviews`（`total`, `very_good`, `good`, `bad` の順に件数） |
| `client.get_balance(token)` | 売上残高（円、整数） |
| `client.get_point(token)` | ポイント数（整数） |

`Reviews` は従来どおり `total, very_good, good, bad = client.get_reviews(token)` と展開できます。

</details>

## 追加の依存関係

ログインや新規登録で CAPTCHA 処理を使う場合は、別途 `capmonster_python` と CapMonster の API キーが必要です。

## トラブルシューティング

- `remember_token_except`：入力が40文字か、前後に空白がないか確認してください。
- `HTTP 302`：別ページに転送されました。ログイン状態を確認してください。
- `Missing field` / `Invalid number`：想定した項目がないか、数値に変換できません。サイトの表示や HTML 構造が変わっていないか確認してください。


## todo

- 商品の投稿、編集
