REPTILE NOTE v0.5.4 — bottom navigation and compact roster details

変更内容
- 下部ナビゲーションを「ホーム・予定・記録」の3項目に整理。
- 個体一覧と個体詳細（ホーム／個体情報／管理情報）はホーム内に統合したまま。
- 個体一覧カードのお迎え日・体重・長さを1行表示に変更。狭い画面では文字サイズと字間を詰め、入りきらない場合は省略表示します。
- Service Worker cache versionを更新。

GitHub Pagesの公開ファイルをこのフォルダの内容で上書きしてください。Supabase API・SQLの変更はありません。


## 個体ごとのドット絵
`assets/pet-icons/` に個体IDと同じ名前のPNGを配置すると、ホーム一覧と個体詳細ヘッダーの両方に表示します。詳しくは同フォルダの `README_画像の追加方法.txt` を参照してください。画像がない個体は従来のプロフィール写真にフォールバックします。

## 個体ドット絵（v0.5.6）
- `assets/pet-icons/` に6匹分の透過PNGを同梱。
- 個体名に応じて `kukulkan.png` / `kohaku.png` / `shiu.png` / `porta.png` / `zoroaster.png` / `demeter.png` を表示。
- ホームの個体一覧カードと個体詳細ヘッダーで同じ画像を使用。
- 未登録の個体名は従来どおり個体ID名のPNGを探し、見つからない場合はプロフィール写真へフォールバック。


### 画像フォルダの場所について
この版は `asset/pet-icons/`（assetは単数形）から個体アイコンを読み込みます。既存のフォルダ構成に合わせています。GitHubへ反映する際は、このZIP内の `index.html` と `asset/` フォルダをセットで置き換えてください。
