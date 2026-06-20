# ①ニュース機能 要件定義書 v2(引き継ぎ書)

最終更新: 2026-06-20
ステータス: 要件確定・実装方針決定済み。次工程=実装(n8nテンプレート取り寄せ→改造)。
位置づけ: パーソナルAIアシスタント設計書 第2段階「頭脳の振り分け+①」のうち①の確定要件。
          アバター制作フェーズはまばたき・口パク動作確認をもって一旦完了(作り込みは
          別セッション)。本線(第2段階)復帰後の最初の成果物。

---

## 0. ゴールと基本方針

- ゴール: 情報収集を効率化し、好みのアシスタント(キャラ)から楽しく聞けること。
- 独自実装は目的ではない。既存の優れた仕組みがあれば採用・流用してよい(本セッションで
  この方針に基づき調査し、FreshRSS+n8n+LM Studio採用を決定。第6章参照)。
- 全段階で完全に自分専用・非公開・再配信なし(確定)。
  → Yahoo!ニュースRSS・NHK RSSの「個人利用専用」制約は全てクリア。公開/非公開の区別不要。
- 原則ローカル完結・追加課金ゼロ。品質不満時のみ最終要約をClaude API(Batch、要クレジット)
  へ差し替え可能な口を残す段階移行型。

---

## 1. リソースと役割分担

- 収集はLLMでなくスクリプト/ツールの仕事と切り分ける。
- クラウド枠(Anthropic Pro、Genspark Plus、Claude Cowork)は無人パイプラインに組み込めない
  (対話UI/手動専用)ため①の自動部分では不使用。ユーザー手動の補助収集に充てる。
- ローカルLLM:
  - 主力 = Gemma 4 12B(128K, 約7.84GB)。和訳・要約・ダイジェスト生成・深掘り回答・
    好み指示の解釈を担当。
  - Qwen2.5 7B Instruct 1M(約4.36GB) = ①では重複統合をLLM不使用にしたため出番減。
    将来の大量軽量分類用の控えとして残す。
- 読み上げ = 完成済みのIrodori-TTS + Open-LLM-VTuber。
- 環境: RTX 5070 Ti 16GB / RAM 64GB / LM Studio・Ollama導入済み。

---

## 2. VRAM運用方針(重要)

- Qwen2.5とGemma 4の同時常駐は16GBでは溢れるため行わない。
- ①バッチ相で使うLLMは原則Gemma 4のみ。
- バッチ相(無人・早朝)と会話相(ユーザー対話中=会話用Gemma稼働中)は時間的にズレるため、
  Gemma 4を時分割で使えば破綻しない。
- 重複統合をLLM不使用の機械的方式にしたため、バッチ中のモデル切替も発生しない。
- ★LLMサーバーはLM Studioに一本化(第6章で確定)。Open-LLM-VTuberの会話用Gemma 4と
  ①の要約用Gemma 4を同一LM Studioインスタンスで共用。時分割運用は上記の通り維持。

---

## 3. 対象ジャンルとソース

対象7ジャンル: 政治(中心)/経済・株式/科学/IT/AI(趣味寄り)/スポーツ/さいたま市地域。
芸能は対象外。ソースは重複許容(取りこぼし防止・論調差・重要度判定への転用)。
海外AIソースは深掘り不要だが和訳必須(Gemma 4が和訳してダイジェストに混ぜる)。

### 確定ソースリスト(2026-06-20検証・実URL疎通確認済み)

**政治**
- NHKニュース政治: https://news.web.nhk/n-data/conf/na/rss/cat4.xml
- NHK主要ニュース: https://news.web.nhk/n-data/conf/na/rss/cat0.xml
- Yahoo!トピックス国内: https://news.yahoo.co.jp/rss/topics/domestic.xml
- 共同通信: https://news.yahoo.co.jp/rss/media/kyodonews/all.xml

**経済・株式**
- JPXマーケットニュース(公式): https://www.jpx.co.jp/rss/markets_news.xml
- JPX売買停止情報(公式): https://www.jpx.co.jp/rss/equities-suspended.xml
- NHKニュース経済: https://news.web.nhk/n-data/conf/na/rss/cat5.xml
- Yahoo!トピックス経済: https://news.yahoo.co.jp/rss/topics/business.xml
- 会社四季報オンライン: https://news.yahoo.co.jp/rss/media/shikihoz/all.xml
- あたらしい経済: https://news.yahoo.co.jp/rss/media/neweco/all.xml

**科学**
- NHKニュース科学・医療: https://news.web.nhk/n-data/conf/na/rss/cat3.xml
- Science Portal(JST): https://news.yahoo.co.jp/rss/media/sportal/all.xml
- sorae(宇宙): https://news.yahoo.co.jp/rss/media/sorae_jp/all.xml
- Yahoo!トピックス科学: https://news.yahoo.co.jp/rss/topics/science.xml

**IT**
- ITmedia NEWS: https://news.yahoo.co.jp/rss/media/zdn_n/all.xml
- Impress Watch: https://news.yahoo.co.jp/rss/media/impress/all.xml
- CNET Japan: https://news.yahoo.co.jp/rss/media/cnetj/all.xml
- ギズモード・ジャパン: https://news.yahoo.co.jp/rss/media/giz/all.xml
- Yahoo!トピックスIT: https://news.yahoo.co.jp/rss/topics/it.xml

**AI(海外は要和訳)**
- TechCrunch AI(英・疎通確認済): https://techcrunch.com/category/artificial-intelligence/feed/
- VentureBeat AI(英・実装時に再確認): https://venturebeat.com/category/ai/feed/
- WIRED.jp: https://news.yahoo.co.jp/rss/media/wired/all.xml
- 36Kr Japan: https://news.yahoo.co.jp/rss/media/krjapan/all.xml

**スポーツ**
- NHKニューススポーツ: https://news.web.nhk/n-data/conf/na/rss/cat7.xml
- Yahoo!トピックススポーツ: https://news.yahoo.co.jp/rss/topics/sports.xml
- (関心競技が決まれば専門ソース追加: GOAL/Full-Count/MLB公式 等)

**さいたま市地域(必須)**
- さいたま市公式新着情報(一次・疎通確認済): https://www.city.saitama.lg.jp/news.xml
- 埼玉県県政ニュース: https://www.pref.saitama.lg.jp/news/news.xml
- 埼玉県注目情報: https://www.pref.saitama.lg.jp/chumoku/chumoku.xml
- 埼玉新聞(Yahoo経由・実装時疎通確認): https://news.yahoo.co.jp/rss/media/saitama/all.xml
- Yahoo!トピックス地域: https://news.yahoo.co.jp/rss/topics/local.xml

注:
- NHKは2025年10月の法改正で新ドメイン(news.web.nhk)に変更済み。上記が新URL。
- さいたま市公式は行政の庶務的お知らせ(休館日・募集等)が混在。後述suppressフィルタが特に有効。

---

## 4. 好み設定ファイル(JSON・トリガーワード制御)

ユーザーの好みを永続JSONとして保持。毎朝バッチがダイジェスト生成前に読み、フィルタと
優先度づけに反映。ユーザーによる手編集も可能。

### 構造例

```json
{
  "version": 1,
  "updated_at": "2026-06-20T09:00:00+09:00",
  "genres": {
    "politics": { "enabled": true,  "detail": "full",   "max_items": 5 },
    "economy":  { "enabled": true,  "detail": "full",   "max_items": 5 },
    "science":  { "enabled": true,  "detail": "normal", "max_items": 3 },
    "it":       { "enabled": true,  "detail": "normal", "max_items": 4 },
    "ai":       { "enabled": true,  "detail": "full",   "max_items": 5 },
    "sports":   { "enabled": true,  "detail": "brief",  "max_items": 2 },
    "local":    { "enabled": true,  "detail": "normal", "max_items": 3 }
  },
  "suppress": [
    { "match": "休館日", "scope": "local", "mode": "exclude" },
    { "match": "募集",   "scope": "local", "mode": "demote"  }
  ],
  "boost": [
    { "match": "日銀",     "scope": "economy" },
    { "match": "さいたま市", "scope": "local"  }
  ],
  "translate_genres": ["ai"]
}
```

- `genres`: ジャンルごとに enabled(掲載可否)/detail(full厚め・normal標準・brief見出し中心)/
  max_items(拾う最大件数)。
- `suppress`: 除外・抑制。mode=exclude(完全除外)/demote(残すが降格・短文化)、scopeで範囲指定。
- `boost`: 関心強化。指定キーワードの優先度を上げる。
- `translate_genres`: 和訳対象ジャンル。現状 ai。
- 最終重要度 = 報道社数(統合時に算出) + boost − demote。

### トリガーワード制御(必須)

設定変更は明示的トリガーワードで宣言された時のみ発動(雑談の誤反映防止のための必須要件)。
フロー: トリガーワード宣言 → Gemma 4が変更内容を解釈 → キャラが「『〇〇の設定にします』、よいか」と
確認 → ユーザー承認 → JSON更新(updated_at更新)。承認前は書き込まない。トリガーワードの具体語は
未定(第7章)。

---

## 5. 処理フロー

### バッチ相(無人・早朝・会話用Gemmaと非衝突)

1. 収集: 全RSSを順次取得(重複許容)。各記事のタイトル・リード文(description)・URL・
   ソース名・配信日時を抽出しID付与、当日記事リストに保存。本文は取得しない。
   1ソースの取得失敗は飛ばして続行。
2. 重複統合(類似度方式・LLM不使用・CPUのみ): タイトル正規化(記号除去・簡易分かち書き)後、
   類似度(Jaccard/コサイン等)でしきい値超を同一グループ化。グループごとに報道社数を記録。
3. 好み適用: 設定ファイルを読み、suppress(exclude/demote)・boost適用。
   最終優先度を算出し、ジャンルごとmax_items件まで上位選抜。enabled:false はスキップ。
4. 和訳(Gemma 4・translate_genres対象のみ): 対象ジャンルの英語記事のタイトル+リード文を
   日本語化。ここでGemma 4ロード。
5. ダイジェスト生成(Gemma 4・続けて実行): 選抜・和訳済みグループをジャンルごとに渡し、
   detail設定に応じた長さで生成。同一出来事グループは複数社情報を統合し1本化。
   各話題に深掘り参照用の番号/識別子を付与。当日ニュースデータ(記事リスト+グループ+
   ダイジェスト)を保存。和訳と要約は同一Gemmaで連続実行(モデル切替なし)。
6. 読み上げ: ダイジェストをIrodori-TTS+Open-LLM-VTuberでキャラが読み上げ。

### 会話相(随時)

- 深掘り: 当日データの該当話題から元記事URLを引き、その時点で本文をオンデマンド取得
  → キャッシュ保存 → Gemma 4で詳細回答 → 読み上げ。二度目以降はキャッシュ即答。
  取得失敗の影響はその1件に限定。
- 好み変更: 第4章のトリガーワードフロー。

---

## 6. 実装方針(本セッションで調査・決定)

### 既存事例調査の結論

同種の「RSS収集+ローカルLLM要約+定時配信」は実証済みの王道パターン。実例(note: Ollama+
FreshRSS+Python+cron→チャット通知)で「毎日の情報収集を1-2分に短縮」と報告あり。
教訓: (a)分類精度は完璧にならない、(b)最重要は「無理なく毎日継続」。本システムのゴールと一致。

### 採用スタック: FreshRSS + n8n + LM Studio

- FreshRSS: RSS収集・購読管理・カテゴリ分けを担当。自前の収集スクリプト不要。APIあり。
- n8n: 収集→統合→要約→配信の配管。既製テンプレート多数(RSS→ローカルLLM要約→配信)を
  土台に改造。コード最小化。設計書では第3段階予定だったが①で前倒し採用。
- LM Studio: ★Ollamaでなくこちらに一本化。理由はOpen-LLM-VTuberがLM Studio前提のため。
  LM/OllamaともOpenAI互換API(LM Studio: localhost:1234/v1、Ollama: localhost:11434/v1)
  なので、n8nから接続先URLを変えるだけで動く。新規導入を増やさず既存VTuber構成と揃える。
  会話用と要約用のGemma 4を同一LM Studioで共用、VRAM時分割運用(第2章)。

### コスト

n8nはセルフホスト版(Community Edition)がライセンス無料・実行回数無制限。
実行課金があるのは有料のn8n Cloud(月$20〜)で、こちらは不使用。自前PCで動かすので
サーバー代も不要。個人利用ゆえライセンス制限(商用再販等)にも非抵触。追加課金ゼロを維持。

### 独自作り込みが必要な箇所

既製テンプレートはTelegram/Slack/WhatsApp配信どまり。「キャラに読み上げさせる」最後の
一段(n8n→Open-LLM-VTuber/Irodori-TTS連携)のみ独自実装が必要。価値をここに集中。

### 当初の自前設計との関係

要件定義(第3〜5章)は「何を作るか」の仕様として完全に有効。「どう実装するか」を
FreshRSS+n8n+LM Studioに寄せる、という関係。

### 将来の発展候補(調査で得た知見)

- OSS「Newsku」: LLMが記事を重要度スコアリングし自然言語で好みを伝えるRSSリーダー。
  好み設定の進化形の参考。作者談「スコアリングはGPT-OSS 20Bが好結果、Qwen3は何でも
  重要判定しがち」→ スコアリング用途はモデル選びが効く。
- 好みの自動学習: 読書行動からの加点、直近3ヶ月の移動窓でフィルターバブル防止、
  多視点ラベル付け(分析/速報/意見/解説)など。将来「育てる」を自動化する際の参考。

---

## 7. 未確定事項・次のアクション

- 類似度しきい値の具体値(運用しながら調整)。
- バッチ自動起動方式(n8nのスケジュールトリガー/cron等)。
- 埼玉新聞・VentureBeatの疎通確認。
- トリガーワードの具体語の選定(誤発動しにくく言いやすい語)。
- 当日ニュースデータの保存形式。
- ★次工程: n8nの該当テンプレート(RSS→ローカルLLM要約→配信)を取り寄せて中身を読み、
  7ジャンル・好み設定・キャラ読み上げに合わせた改造ポイントを具体化する。
