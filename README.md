# enpack

`enjanken/` は EnJanken の試遊版 261201 用。公式 Minecraft Launcher で EnLauncher が追加した EnJanken プロファイルを起動すると、Minecraft 26.3、Fabric Loader 0.20.1 の環境に5つの Mod がそろいます。EnJanken Client の版別 JAR は `artifacts/enjanken/261201/` に置いています。[EnJanken のパック](enjanken/pack.toml)

`enroyale/` は Minecraft 26.3 / Fabric Loader 0.19.5 用のクライアントパックです。Fabric API、Fabric Language Kotlin、Strata、EnPvP Client、縮むリングを描く Enring、導入 MOD の一覧を表示する Mod Menu、描画を軽くする Sodium、シェーダーを使える Iris Shaders、近接ボイスチャットの Simple Voice Chat、飛行船の床に乗った自分を船と一緒に動かす EnPvP Airship を必須で配布します。各版とダウンロードハッシュは [pack.toml](enroyale/pack.toml) と [MOD メタデータ](enroyale/mods/) で固定します。

既存参加者は 26.3 対応インストーラを再実行してプロファイルを更新します。その後の MOD 同期は既存の unsup が起動時に行います。

EnPvP Client・EnPvP Airship・Enring の版別 JAR は `artifacts/enpvp-client/<version>/`・`artifacts/enpvp-airship/<version>/`・`artifacts/enring/<version>/` に置き、GitHub Pages から配布します。公開済みの JAR は置き換えず、変更時は新しい版のパスと SHA-256 をメタデータへ登録します。サーバー更新より先にパックを公開し、参加者の導入を確認してください。

メタデータを変更したら `enroyale/` で `packwiz refresh` を実行します。TOML はハッシュの一致を保つため LF で保存します。

```sh
python scripts/verify_pack.py --download
python scripts/verify_pack.py enjanken --download
```

この検証はインデックスのハッシュ鎖と外部 JAR の実体を確認します。EnPvP Client は同じリポジトリ内の配布 JAR と照合するため、PR が未マージでも検証できます。Minecraft の起動確認は実際の Fabric クライアントで別途行います。
