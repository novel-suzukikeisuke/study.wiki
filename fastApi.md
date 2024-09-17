## fastAPI書き方
> 概要

- 定義: Pythonで構築された、APIの作成を迅速に行えるWebフレームワーク。
- 主な特徴: ドキュメントを自動で生成する機能.直感的にコードが書ける(VScodeなどで自動補完機能がある)
  - ドキュメント生成 : Swagger UIを利用してAPIのエンドポイントやパラメータを視覚的に確認することができる
  - URL : http://127.0.0.1:8000/docs
  - 参考URL : https://zenn.dev/egg_glass/books/fastapi-for-starters/viewer/openapi

> インストール
```
pip install fastapi uvicorn
```
- uvicorn : PythonのWebサーバとWebアプリケーションが通信するためのWSGIの後継のインターフェース定義の事

> 起動
```
uvicorn main:app --reload
```

> コード例
```
from fastapi import FastAPI

// FastAPIのインスタンスを作成
app = FastAPI()

// GETメソッド。'/'を呼び出した時に"Hello": "World"が表示される
@app.get("/")
def read_root():
    return {"Hello": "World"}

// GETメソッド。'http://127.0.0.1:8000/items/5?q=somequery'を呼び出した時に"item_id": 5, "q": "somequery"が表示される
@app.get("/items/{item_id}")
def read_item(item_id: int, q: str = None):
    return {"item_id": item_id, "q": q}
```
- @(デコレーター)と呼ばれ、関数を受け取り、関数を戻り値とする関数のこと


## fastAPI　OAuth
- トークンベースの認証・認可を可能とする
- アクセス許可の範囲を指定し、アプリケーションがどのリソースにアクセスできるかを制限することができる
- OAuthは複数のSNSやWebサービスを連携して動作させるための仕組み
  - TwitterとFacebookを連携し、Twitterでつぶやいた内容をFacebookで自動的に投稿する、といったことを実現できる
- 参考URL : https://www.tdk.com/ja/tech-mag/knowledge/147#:~:text=OAuth%E3%81%A8%E3%81%AF%E3%80%81%E8%A4%87%E6%95%B0%E3%81%AE,%E9%80%A3%E5%8B%95%E3%81%8C%E3%81%A7%E3%81%8D%E3%82%8B%E3%81%AE%E3%81%A7%E3%81%99%E3%80%82

> python-jose のインストール
```
pip install python-jose[cryptography]
```
- JWTトークンの生成と検証を行うために必要

> passlibのインストール
```
pip install passlib[bcrypt]
```
- パスワードのハッシュを処理するために必要

## Paydantic（型定義）
- データのバリデーションや型ヒントを提供する

> コード例
```
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class Item(BaseModel):
    name: str //string型でなければエラー
    price: float //float型(小数点を含む数値)型でなければエラー
    is_offer: bool = None //boolean型?(値があればtrue, なければfalse)でなければエラー

@app.put("/items/{item_id}")
def update_item(item_id: int, item: Item):
    return {"item_name": item.name, "item_id": item_id}
```
- 型定義の時にNoneをつけると必須ではなくなる。

> Union
```
class User(BaseModel):
    username: str
    email: Union[str, None] = None //string型か空の値のみ許可される
    full_name: Union[str, None] = None //string型か空の値のみ許可される
    disabled: Union[bool, None] = None //boolean型か空の値のみ許可される

```