# パーソナルAIアシスタント 設計書

最終更新: 2026-06-12(第4版)
ステータス: 第1.5段階(声の差し替え+感情制御)到達済み / 次はLive2D表情連動の確認とキャラ2人登録

---

## 0. このプロジェクトの目的

メインPC上に常駐するデスクトップAIアシスタントを構築する。
アバターと音声(TTS)を備え、情緒豊かに会話できる。テキスト対話も可能。
出先からも確認できる体制(リモート/配信)を持つ。

クラウドAIは高コストなので「高度な判断」に限定使用し、
日常処理はローカルLLMで完結させて従量コストを抑える。

着想の原点: 既製アプリ「Rinon Voice Lab」(他者作)を利用者として体験し、
「LLM文章生成 + Irodori-TTSの感情制御」の組み合わせの面白さに気づいたのが発端。
本プロジェクトはその発想を、特定用途アプリではなく常駐型の汎用アシスタントへ
展開するもの。

---

## 1. 実現したい機能(①〜⑤)

1. 興味分野の情報収集・要約。自分専用ニュース番組を生成し、読み上げ or
   TTS文章をスマホ等へ配信。
2. Googleカレンダー確認。当日スケジュール提示+予定に付随した調べ物を
   定時実行して提示。
3. 先の日程を見て「これをやっておくべきでは」とサジェスト。
4. 仕事の履歴を見て「今日はこうしては」「ここを回れていないのでこの順で」
   と提案。※機密データを扱うためローカルLLM限定。
5. データ蓄積・記録の蓄積で提案品質を改善(④を育てる仕組み=⑤)。

---

## 2. 全体アーキテクチャ ── 四本柱

繋ぎ目を減らすため、配管(n8n)を中央ハブにした星形構成にする。
各部品はハブとだけ会話し、部品同士は直接繋がない(差し替えやすさのため)。

### 柱1: 頭脳(判断)
- 高度・一般的な判断、文章生成: クラウド(Claude / Claude Cowork)
- 機密データの分析(④): ローカルLLM限定
- 振り分け(ルーティング)で軽い処理はローカル、難しい処理だけクラウドへ
- コスト戦略: 定時バッチ処理はBatch API(従量の約50%オフ)を活用
- ローカル実行基盤: LM Studio(ネイティブ導入済・稼働確認済)。
  OpenAI互換サーバー(localhost:1234)で接続。
- 常用ローカルモデル(暫定): google/gemma-4-12b(Q4_K_M)。
  日本語の語りが滑らかで「語り役」に向く。
- モデル選定の指針(2026-01調査):
  - 日本語×アシスタント万能型: Qwen3-14B(Q4_K_M, Apache 2.0)が有力。
    Qwen2.5-32B相当の性能を16GBで動かせ、賢さ・指示追従・要約に強い。
  - 情緒・口調の自然さ: Gemma系が出やすい。
  - 住み分け案:「裏方の素材生成=Qwen3、表のしゃべり=Gemma系」。
    キャラyamlごとにLLMを個別割当できる標準機能と噛み合う。

### 柱2: ガワ(語り・見た目)
- 基盤: Open-LLM-VTuber(導入済・常駐会話まで確認)。Chrome推奨(Edge/Safariは不具合)
- LLM/TTS/ASRはキャラごとに個別指定が可能(標準機能)
- TTS: Irodori-TTS(OpenAI互換のIrodori-TTS-Server経由で別プロセス接続)
  - 声の当て(参照音声)はすでに確保済み
- ASR(音声認識): 標準のsherpa-onnx(SenseVoiceSmall)はCPUで動作可(実機で稼働確認)
- 既知の標準内蔵ツール: このバージョンは 'time' と 'ddg-search' のMCPツールを
  最初から内蔵接続している(起動ログで確認)。第4段階のMCP設計時に
  この既存経路の存在を考慮する。

### 柱3: 記憶(蓄積)
- 中核記憶は外部のMem0等で自前設計する方針(下記3章)
- ※Open-LLM-VTuber内蔵の長期記憶はv1.2.0でLetta(旧MemGPT)ベースで復活済。
  ただし会話レイテンシが増える。構想の中核記憶(全キャラ共有プール/
  機密ローカルプール)は別途設計する二段構え。最小構成では内蔵Lettaはオフ(実機でも未使用)。

### 柱4: 配管(オーケストレーション)
- 基盤: n8n(セルフホスト)
- 役割: 定時トリガー、各ツール間のバケツリレー、確定的な流れの自動化
- ※判断はここに置かない。臨機応変な判断はエージェント(柱1)の仕事。

---

## 3. 記憶の3分類(複数キャラ設計の背骨)

| 種類 | 内容 | 共有範囲 |
|------|------|----------|
| ユーザー記憶 | 好み、仕事履歴 | 全キャラ・全頭脳で共有 |
| 世界の事実 | ①で集めたニュース、②で調べた結果 | 全キャラ・全頭脳で共有 |
| 会話履歴 | そのキャラとの会話の思い出 | キャラごとに分離 |

合言葉:「ユーザー記憶と事実は共有、人格の色付けはキャラ別」

※ユーザー記憶のうち「機密(報告書・名簿)」は、
  ローカルから絶対に出さない閉じたプールに置く(柱1のローカルLLM限定)。

候補: Mem0(user_id / agent_id で名前空間を分けられる)。
他候補: Letta, Memobase, LangMem。

---

## 4. 複数キャラ・着替え・掛け合いの設計

### キャラと衣装(気分)は階層を分ける
- キャラ単位で決まる: 名前、性格(persona)、しゃべり方、声、専用会話履歴
- 衣装(気分)単位で決まる: 見た目の画像のみ(性格・記憶は変えない)
- これで「着替えても別人化しない」事故を防ぐ

### キャラ像
- 独立した別キャラが複数。各キャラは気分で着替える(画像表現)。
- アバターは2D(Live2D/差し替え画像)で進める。3Dは負荷・制作コスト過大。

### Open-LLM-VTuberでの実装
- charactersフォルダに .yaml を置くだけでキャラ追加・フロントで切替可能(標準機能)
- 各キャラyamlで persona_prompt / live2d_model / avatar / 使用LLM・TTS・ASR を個別指定
- 日本語化のコツ: persona_promptを日本語で書き「必ず日本語で応答」を明記。
  指示は前方に置くほど効きやすい(実機で確認)。

### 提案の出し方(重要原則)
- 提案の中身(事実)は共有プールから作り、全キャラ共通
- 最後に「アクティブなキャラの口調で言い換える」二段構え
- → キャラが増えても提案品質が分裂しない

### 声と感情の使い分け(Irodori-TTS)── v3で具体化
- ベース声(固定): リファレンス音声方式 or Speaker Inversion(再利用可能な埋め込み)
- 気分の声色(可変): VoiceDesign(キャプション指定)+ 絵文字での感情制御
- 感情制御の方式(確定): 文章生成側(LLM)が台詞と感情を同時に決める。
  推測による後付けはしない。LLM出力を2経路に流す:
  * 声色 → Irodori-TTS(本文に感情絵文字を埋め込む / VoiceDesignキャプション)
  * 表情 → Live2D(LLMが感情キーワードを出力→exp_01〜08が切替。標準機能)
- Irodori-TTS-Server仕様の要点(詳細はhandover参照):
  OpenAI互換 POST /v1/audio/speech。voiceに参照音声ID、inputに本文(絵文字込み可)、
  irodori拡張で num_steps / cfg_scale 等を制御。既定ポート8088。
- ★実装時の検証事項【決着・2026-06-12】: 絵文字は本文経由でOpen-LLM-VTuberから
  Irodoriへ送れることを確認。許可外絵文字の異音・絵文字のみチャンクの422問題は、
  中継サーバー irodori-emotion-relay(別リポジトリ・非公開, :8099)を間に挟んで
  正規化することで解決済み。構成は 12393→8099→8088。VoiceDesignキャプションは
  現行500M-v3が非対応のため未着手(将来課題)。

### 掛け合い(複数同時出演)
- Open-LLM-VTuberのグループチャット機能で可能(現状ドキュメント薄め)
- 発話順制御・音声衝突・コスト増・矛盾防止の難所があるため最後に実装
- 矛盾防止は「事実は共有プール」設計で自然に解決

---

## 5. 機能別の役割分担

### ②③(カレンダー+定時調べ物+サジェスト)
- Claude Cowork(スキルMD)等が「素材(事実+提案骨子)」を生成
- ガワがアクティブキャラの口調に変換して読み上げ
- 詳細はDiscordへ投稿(出先確認・スマホ配信を兼ねる)
- 流れ: 定時トリガー → カレンダー確認&調べ物 → サマリー生成
        → Discord投稿 → 要点をガワが読み上げ
- ※Cowork等のカレンダー連携/定時実行の対応範囲は製品仕様依存。
  制約があればカレンダー読取&定時実行だけローカルスクリプトに分離。

### ④⑤(履歴からの提案・育成)
- 機密データを読む工程はローカルLLM限定
- クラウドに渡せるのは匿名化・抽象化された問いだけ
  例: 個別履歴はローカル処理、クラウドには「巡回計画の一般的コツは?」のみ
- 名簿システムにAI用IDを作り、アクセス権限を明示管理
- 一度で完成させず、会話でフィードバックを記憶に溜めて提案を育てる(=⑤)

---

## 6. 接続方式(神経)

- 構成: n8nを中央ハブにした星形。部品同士は直接繋がない。
- 方言は3つ、相手の対応に応じて使い分け:
  - Webhook: URLを叩いて処理開始/結果受け渡し(n8n標準、最も汎用)
  - REST API: Googleカレンダー、Discord、Irodori-TTS-Server(OpenAI互換)、
    LM Studio(OpenAI互換)
  - MCP: エージェントに「道具」を安全に渡す規格。④の機密データ受け渡しで活用
- 機密経路は物理的に分離: 報告書・名簿はローカルLLMにのみ接続。
  MCPの道具はローカルエージェントにのみ公開し、クラウド側には渡さない。
- 記憶も「読み書きできる道具」として口を一つ作り、全頭脳で共有。
- ※ガワが標準で内蔵するMCPツール('time','ddg-search')の存在に注意。
  ④の機密分離を設計する際、この既存経路がクラウド頭脳に露出しないか確認する。

### 設計上の勘所
- 繋ぎ目の「データの形」を最初に固定する
  (例: 日付・要点リスト・詳細本文・読み上げ用短縮版・感情指定 を持つひとかたまり)
  → 頭脳や声を差し替えても受け取る形が変わらず壊れない
  → 感情(絵文字/キャプション/表情キーワード)もこの「形」に含める設計が望ましい
- 最初から全部MCPにしない。Webhook/REST APIで配管を通し、
  ④の機密受け渡しに来てからMCPを導入する。

---

## 7. ハードウェア環境

- GPU: RTX 5070 Ti 16GB / システムRAM 64GB
- 14B〜32B級の量子化ローカルLLMが快適に動く水準。
  「高度な判断だけクラウド」方針が成立する。
- 既存環境: ComfyUI 利用経験あり。Ollama は Docker 化して運用中。
  LM Studio はネイティブ導入済み(本プロジェクトの第一候補・稼働確認済)。
  CUDA Toolkit/cuDNN はバージョン相性対策で基本Docker側で管理する方針。

### ドライブ運用(確定)
- プログラム系=C(空き3.15TB)、成果物/ポータブル/ゲーム=D
- C:\AI\ をAI関連の親フォルダ、C:\AI\Models_Shared\ を共通モデル置き場に
- 本体は C:\AI\Open-LLM-VTuber\、共通モデルは C:\AI\Models_Shared\ 配下

### 最小構成ではホストへの素のCUDAインストールは不要(達成済)
- 頭脳: LM Studio が CUDA を内蔵し単体でGPU動作 → 本体へのCUDA不要
- ASR: 標準 sherpa-onnx は CPU で十分 → GPU/CUDA不要
- TTS: 最小構成は edge-tts(クラウド)で確認済。
  Irodori-TTS-Server は uv の cu128 extra でCUDA版PyTorchを別環境に用意
  (ホスト本体には素のCUDAを要求しない)
- 下準備ツール導入済: Git 2.54 / FFmpeg 8.1.1 / uv 0.11.19、Python 3.10.20

### VRAM注意
- LLM(gemma-4-12b ≒7.56GB)とIrodori-TTS(500M, 軽量)のVRAM取り合いを実機で要確認。
  窮屈ならLLM量子化を深める/Speaker Inversionで軽量化。

---

## 8. アバター(Live2D)制作パイプライン ※後段フェーズ

### 最小構成では既成モデルを使う(自作に踏み込まない)
- 現状はOpen-LLM-VTuber付属サンプル(mao_pro)で会話を立ち上げ済み
- 「会話が楽しいか/好みの声で話しかけたくなるか」の検証を優先

### オリジナル化のパイプライン(愛着フェーズ)
1. ComfyUI(Illustrious系)で原画を生成
2. See-Throughノード(2026年登場)でLive2D用にレイヤー分割PSDを自動生成
   - 隠れたパーツも推測して描き足してくれる
   - 5070 Ti で 1280×1280 の分割に約30分。ガチャ要素あり(複数回試す前提)
3. GIMP等で加筆修正
4. Live2D Cubism(無料FREE版あり)でモデリング(=新しく覚える中心作業)
   - 書き出しは互換性のためターゲットを Cubism 4.0(SDK4.0)に下げると安定

### 原画生成のルール(超重要)
- 必ず「正面向き」(斜めは厳禁=実例での最大の反省点)
- 表情は「無表情に近い基本顔」(後で表情を作る土台)
- パーツが重ならないこと:
  - 腕は体の横に自然に下ろした立ち姿(Tポーズ不要)
  - NG: 手を前で重ねる/組む、腕クロス、腰に手、手を上げる、頬に手、髪が顔に大きくかかる
- 衣装違い(着替え)は「ポーズ・構図・表情を固定し、衣装タグだけ差し替え」て量産

### 原画の解像度
- 縦長(ポートレート)。Illustrious系の定番 832×1216
- Live2Dは拡大変形するので解像度は高めに。Hires 2倍で 1664×2432(2K前後)目安
- See-Throughの処理時間・VRAMを見て重ければ一段下げる

### ComfyUI 原画プロンプト(Illustrious系・たたき台)
Positive:
  solo, 1girl, looking at viewer, facing viewer, front view, straight-on,
  standing, arms at sides, full body, symmetrical,
  expressionless, closed mouth, neutral expression,
  simple background, white background
Negative:
  (crossed arms:1.3), (arms crossed:1.3), hand on hip, hands on hips,
  hand up, hands up, holding, hand on own face, hand near face,
  arm across body, (from side:1.4), (from behind:1.4), profile,
  (three quarter view:1.3), looking away, looking to the side,
  turning, leaning, dynamic pose, action pose,
  open mouth, hair over one eye, hair covering face,
  multiple views, multiple girls, cropped, lowres
※無表情が色気側に振れたら serious や :| を軽く足して基本顔に寄せる

---

## 9. 段階的な進め方

- 第1段階(最小構成): ガワ常駐+会話。★到達済み(2026-06-11)★
  - 達成: Open-LLM-VTuber常駐 + LM Studio(gemma-4-12b)で日本語会話 + ASR稼働
  - 残: 声をIrodori-TTSに差し替え(好みの声に) / キャラ2人登録&切替
- 第1.5段階(声+感情制御): ★到達済み(2026-06-12)★
  - 達成: Irodori-TTSへ差し替え(好みの声) + 絵文字による感情制御(声色)。
    中継サーバー irodori-emotion-relay を新設し案Cで決着。
  - 残: Live2D表情連動の確認 / キャラ2人登録&切替
- 第2段階: 頭脳の振り分け+①(Batch APIでニュース要約→配信)。
- 第3段階: 記憶層(Mem0等)導入。共有プールとキャラ別履歴を分離(背骨)。
            ②③のカレンダー連携。n8n配管を通す。
- 第4段階: ④⑤(機密ローカル分析+フィードバック育成)。MCP導入。
- 最終フェーズ: 複数同時出演・掛け合い。Live2Dオリジナル化(愛着フェーズ)。

---

## 10. 採用候補ツールまとめ

- ガワ: Open-LLM-VTuber(MIT)── 導入済 C:\AI\Open-LLM-VTuber
- TTS: Irodori-TTS / Irodori-TTS-Server(OpenAI互換, MIT)
  - 対象モデル: Aratako/Irodori-TTS-500M-v3
- TTS中継: irodori-emotion-relay(自作・非公開, C:\AI\irodori-emotion-relay)
  ── 絵文字正規化の中継層。詳細は当リポジトリ docs/ 参照
- ローカルLLM実行: LM Studio(ネイティブ・稼働確認済)/ Ollama(Docker運用中)
  - 常用モデル: google/gemma-4-12b。検討: Qwen3-14B
- 記憶: Mem0(候補: Letta, Memobase, LangMem)
- 配管: n8n(セルフホスト)
- クラウド頭脳: Claude / Claude Cowork
- 原画生成: ComfyUI(Illustrious系)
- Live2D化: See-Through(ComfyUIノード)→ GIMP → Live2D Cubism
- ※OpenClawは当面不採用

---

## 11. 導入の手間(Open-LLM-VTuber)── 実施済み・記録として保持

- 下準備: Git / FFmpeg(必須) / uv をインストール(winget一発ずつ)
  - 実績: Git.Git / Gyan.FFmpeg / astral-sh.uv。uv導入後はシェル再起動でPATH反映
- 本体取得: git clone --recursive(サブモジュールfrontend/live2d-models込みが必須)
  または Releaseページから Open-LLM-VTuber-v1.x.x.zip(Code>Download ZIPはNG)
  ※パスに日本語(全角)を含めない(半角パスに置く)
- セットアップ: プロジェクト直下で uv sync(.venv作成)
  → config_templates\conf.default.yaml を conf.yaml にコピー
  → conf.yaml 編集(LM Studio接続)→ uv run run_server.py → Chromeで :12393
- LM Studio接続のconf.yaml要点(実績):
  * basic_memory_agent.llm_provider: 'openai_compatible_llm'
  * openai_compatible_llm.base_url: 'http://localhost:1234/v1'(末尾/v1必須)
  * llm_api_key: 任意の非空文字列(例 'lm-studio')
  * model: LM Studioのモデル識別子をそのまま(例 'google/gemma-4-12b')
- デスクトップ(ペット)モードは Open-LLM-VTuber-Web の Electron クライアント

---

## 12. Irodori-TTS-Server 接続メモ(第1.5段階・実装済み/記録として保持)

- 導入: git clone github.com/Aratako/Irodori-TTS-Server
  → uv sync --extra cu128 → cp .env.example .env
- 起動: uv run python -m irodori_openai_tts --host 0.0.0.0 --port 8088
- 確認: curl http://localhost:8088/health、GET /v1/models
- 参照音声: voices/ にwav等を置く(ファイル名=voice ID)。voices.jsonで対応付けも可
  → 確保済みの参照音声をここに配置
- 既存Irodori環境(モデル/参照音声)の流用: IRODORI_CHECKPOINT 等で
  ローカルチェックポイントを指定可能。Rinon Voice Labの内部wrapperとは別物なので
  サーバーの皮は新規に立てる想定(モデル/音声は使い回し可)
- 感情制御の渡し方(本プロジェクトの肝):
  * 絵文字: input本文に埋め込む(標準連携でも本文経由なら通る公算)
  * VoiceDesignキャプション/irodori拡張: Open-LLM-VTuber標準連携で渡せるか要検証。
    渡せない場合はTTS中継(n8n/ローカルスクリプト)を挟む
  * 【決着・2026-06-12】絵文字は本文経由で送れることを確認。許可外絵文字の異音と
    絵文字のみチャンクの422は中継サーバー(:8099)で正規化して解決済み。
- 同時実行は既定1件。VRAMはLLM(gemma-4-12b)との取り合いを実機計測
