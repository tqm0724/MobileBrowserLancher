# Mobile Browser Launcher v1.1

Pickle向け縦長ポップアップ起動ツール。外部依存なし。注文確定は自動化しません。

## URLだけで起動

公開先を実際のURLに置き換えてください。

```text
https://launcher.example.com/?url=https%3A%2F%2Fexample.com&w=390&h=844&fit=1&auto=1
```

| パラメータ | 意味 | 既定値 |
|---|---|---|
| url | URLエンコードしたHTTP/HTTPSの起動先 | なし |
| w | 幅（整数、240〜2000） | 390 |
| h | 高さ（整数、300〜2400、幅より大きいこと） | 844 |
| fit | 1: 画面に合わせ縮小、0: 指定サイズ | 1 |
| auto | 1: 自動起動、0: 入力のみ | 1 |

## リンク生成（JavaScript）

```js
const target = 'https://example.com/?a=1&b=2';
const params = new URLSearchParams({url:target,w:'390',h:'844',fit:'1',auto:'1'});
const link = 'https://launcher.example.com/#' + params.toString();
```

`#url=...` 形式も対応。起動先URLがランチャーへのHTTPリクエストに含まれないため推奨。ただし履歴などには残り得ます。注文URLは第三者に共有しないでください。

## Pickleで使う

生成したリンクを開くよう指示します。自動ポップアップがブロックされた場合は起動ボタンを一度押してください。必要に応じてブラウザの通常のポップアップ許可設定を利用してください。ブラウザによってはサイズ指定が無視されます。モバイル端末エミュレーションではありません。注文確定は本人の承認を待ってください。

## Cloudflare Pages

GitHubリポジトリを接続し、フレームワークなし、ビルドコマンドなし、出力ディレクトリはリポジトリルートに設定。Cloudflare Accessで本番とプレビューの両方を保護し、未認証アクセスが拒否されることを確認してください。認証はHTMLには含まれません。
