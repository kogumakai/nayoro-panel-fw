# nayoro-panel-fw

天気パネル（ESP32-S3・JC3248W535）のファームウェア配布用の置き場です。
本体は毎日 3 時と、設定画面の「更新を確認」で、ここの `manifest.json` を読みに来ます。

| ファイル | 中身 |
|---|---|
| `manifest.json` | 最新の版の番号（version）と .bin の場所（url） |
| `weather_panel-vN.bin` | ファームウェア本体 |

本体の版より `manifest.json` の version が大きいときだけ、.bin を取り込んで再起動します。

## 新しい版の出し方

1. `config.h` の `FW_VERSION` を 1 つ上げてビルドする
2. `python tools/make_release.py https://raw.githubusercontent.com/kogumakai/nayoro-panel-fw/main <ビルドでできた weather_panel.ino.bin>`
3. `release/` にできた `manifest.json` と `weather_panel-vN.bin` をここに置いて push する

※ ここは公開の場所なので、ソースコードや `secrets.h` は置かないこと。
