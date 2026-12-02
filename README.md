# overlord-gamebook → Skill形式TRPG「Caerwyn島」

オーバーロード風の**オリジナル**TRPGを、AIエージェントがGM（ゲームマスター）を務めて進行するためのリポジトリです。既存作品の固有名詞・キャラクター・組織は使用しません。

エージェント（Muse / Gemini / Grok / Claude Code 等）はまず [GAMEBOOK.md](GAMEBOOK.md) を読んでください。

## 舞台

異世界側の舞台は、ユーザー提供の地図 **The Isle of Caerwyn** を正本とします。

- 面積 500 km²、人口 約18,000人、3つの男爵領（Three Baronies）
- 地図画像: `assets/caerwyn-map.png`

![Caerwyn島の地図](assets/caerwyn-map.png)
- 世界設定の正本: `skill/world.md` — 地図と本文が食い違う場合は本文の隣接表を優先する

## 形式（tarkov形式からの変更点を含む）

- GMルール: `skill/SKILL.md`
- 生成テンプレート: `skill/generation.md`（PC・本拠・配下・確定イベント表・セーブ作成）
- ゲーム状態（正本）: `state/save.json`
  - 初回起動時に自動生成した内容でセーブを作成し、以降はそのセーブから再開する
  - 保存するのは固定長ステータス、確定イベント表、確定事実の要約のみ。描写や会話の全文ログは保存しない
- ゲーム名称・大陸名・国家名・本拠名・ギルド名・PC名・配下名は、セーブ作成ごとに新規に命名する。固定の公式名は持たない
- 地理（Caerwyn島の地名・隣接関係）だけは全セーブ共通の固定設定とする
