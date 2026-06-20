# パーソナルAIアシスタント 引き継ぎ書 v5(Claude Code 向け指示書)

最終更新: 2026-06-13(第5版 / handover_v5)
用途: Claude Code が次の作業を迷わず実行できるようにする現在地メモ兼指示書。
      まず DESIGN.md(第5版)を読んでから本書で現在地と次アクションを把握すること。
      不明点・仕様の曖昧さは着手前に質問すること。推測で仕様を変えないこと。

---

## このプロジェクトは何か(30秒サマリー)

メインPCに常駐するデスクトップAIアシスタント。アバター+Irodori-TTSで情緒豊かに会話。
五機能(①情報収集要約 ②カレンダー ③日程サジェスト ④仕事履歴提案 ⑤蓄積改善)。
クラウドAIは高度判断のみ、機密はローカルLLM限定。四本柱=頭脳/ガワ/記憶/配管(n8n)。
着想原点は既製アプリ「Rinon Voice Lab」での「LLM文章生成+Irodori-TTS感情制御」体験。

---

## 到達済みの段階(確定事実・実機確認済み)

第1段階(最小構成)到達済み。Open-LLM-VTuber(C:\AI\Open-LLM-VTuber)常駐、Chromeで
localhost:12393、LM Studio(OpenAI互換 localhost:1234)経由で gemma-4-12b による
日本語会話成立、ASR(sherpa-onnx)稼働。

第1.5段階(声+感情制御)到達済み。TTSを Irodori-TTS-Server(:8088)へ差し替え、
中継サーバー irodori-emotion-relay(:8099, C:\AI\irodori-emotion-relay, 別リポジトリ非公開)
を間に挟む案Cで決着。構成は 12393→8099→8088。relay は本文の絵文字を正規化(許可リスト
照合・文頭1個付与・全絵文字除去・空チャンク204スキップ)し、voice/model/response_format は
透過転送する。詳細は当該リポジトリ docs/operation.md・docs/handover.md 参照。

第1.5段階の残タスクは v5 で両方クローズ済み:

- Live2D表情連動を実機確認済み。persona_prompt に表情タグブロックを追記(LLMが
  [neutral][joy][smirk]等の[emotion]形式タグを本文出力→Open-LLM-VTuberが
  model_dict.jsonのemotionMap経由でexp切替)。mao_proで[joy]時に瞳が輝く表情変化を確認。
  relay経由でも表情は動く=「音声=relay/表情=本体ブラケット」の二系統分離が正しく機能。
  conf.yaml は ignore_brackets:True かつ remove_special_char:False で運用(両立する)。
- キャラ2人登録&切替を実機確認済み。デフォルトの「ななさき あい」を正規1人目に昇格、
  「たなまち かおる」を characters/kaoru.yaml で2人目追加。フロント切替で voice が
  追従(ななさき あい→たなまち かおる=tanamachi_kaoru_voice)することを確認。これにより
  relay の voice 透過も実機で裏付け済み。live2d_model_name(mao_pro)・LLM(gemma-4-12b)・
  relay base_url(:8099)は両キャラ共有、persona_prompt(人格/口調)と voice のみキャラ別。

確立した運用パターン(3人目以降を足すときの型):
persona_prompt の共通技術ルール群(必ず日本語応答+声の感情絵文字ブロック<許可リスト・
文頭1個>+表情タグブロック<emotionMapのキーと完全一致する8種>+括弧描写禁止・絵文字単独行
禁止)は全キャラ共有。人格・口調・voice だけキャラ別 yaml で差し替える。

---

## ★次の大作業★ Live2Dオリジナルアバター制作(第2段階の前に差し込み)

方針(ユーザー意思): 機能拡張(第2段階)の前に、キャラの「ガワ」を完成させて
愛着とモチベーションを高める。サンプルmao_proから、ななさき あい・たなまち かおる各自の
オリジナルLive2Dモデルへ移行する。これを次セッションの中心作業とする。

このフェーズはClaude Code単独では完結しない(GUI操作・主観的な絵の良し悪し判断・
Live2D Cubismでの手作業リギングを含む)。Claude Code の役割は、ComfyUIワークフローの
準備・See-Throughノードの導入支援・原画プロンプトの調整・生成物の検品観点の提示・
model_dict.json/conf.yaml への組み込みまで。実際のモデリングはユーザーが手で行う。

### パイプライン全体(4工程)
1. 原画生成: ComfyUI(Illustrious系)で各キャラの正面・無表情・腕を下ろした立ち姿を生成。
2. レイヤー分割: ComfyUI-See-Through ノードで単一原画を最大24枚のセマンティック
   透過レイヤーPSDへ自動分解(髪前/後・顔・瞳・目左右分割等、Live2D直結の単位)。
3. 加筆修正: GIMP等で分割結果を補正(隠れ部分の描き足しは See-Through が推測生成するが
   ガチャ要素あり、複数回試す前提)。
4. リギング: Live2D Cubism(無料FREE版可)でモデリング。書き出しは互換性のため
   ターゲットを Cubism 4.0(SDK4.0)に下げると Open-LLM-VTuber 側で安定。
   ※pixi-live2d-display-lipsyncpatch は Cubism 3〜5 対応・Cubism2非対応(公式確認済)。

### See-Through 導入手順(Claude Code が支援する具体作業)
- リポジトリ: github.com/jtydhr88/ComfyUI-See-through(MIT)。
  研究本体は shitagaki-lab/see-through、論文 arxiv:2602.03749(SIGGRAPH 2026
  conditionally accepted)。
- 導入: ComfyUI/custom_nodes へ git clone → pip install -r requirements.txt → ComfyUI再起動。
  追加依存は4つのみ(diffusers / accelerate / opencv-python / scikit-learn)。
- モデル: 初回HF自動DL。LayerDiff(layerdifforg/seethroughv0.0.2_layerdiff3d)+
  Marigold Depth(24yearsold/seethroughv0.0.1_marigold)。手動配置は
  ComfyUI/models/SeeThrough/ 配下。auto_download=false でオフライン強制可。
- ノード: Load LayerDiff Model / Load Depth Model / Decompose / Save PSD。
  付属 workflows/seethrough-basic.json(1280, steps30, L/R split)を読み込むのが推奨。
- 出力: parts(レイヤー群)→ Save PSD(ブラウザのDownload PSDボタンでPSD取得、
  ag-psdでPython非依存)、preview(再構成プレビュー)。深度PSDも別途出力可。

### VRAM・所要時間の見積り(5070 Ti 16GB 前提・要実測)
- 公式ベンチ(RTX 5090, 1280, steps30, group_offload=OFF): LayerDiff peak allocated
  7.95GB/reserved 13.69GB、Marigold peak 2.49GB、総時間138秒、最小VRAM約16GB。
- → 5070 Ti 16GB はこの最小VRAMに合致。まず group_offload=OFF・1280 で試す。
  VRAMが厳しければ順に: cache_tag_embeds=true(既定)→ resolution_depth=720 →
  resolution=1024 → 最終手段 group_offload=true(2.3〜2.8倍遅いが peak約0.2GB)。
- ★設計書旧記述「5070 Ti で約30分」は過大見積り。実測は数分オーダーの公算。
  実機で計測し記録すること。

### 原画生成のルール(超重要・See-Throughの分解品質を左右する)
- 必ず正面向き(facing viewer, front view, straight-on)。斜め・プロフィールは厳禁。
- 表情は無表情に近い基本顔(expressionless, neutral, closed mouth)。後で表情を作る土台。
- パーツを重ねない: 腕は体の横に下ろした立ち姿(arms at sides)。Tポーズ不要。
  NG=腕クロス/手を前で組む/腰に手/手を上げる/頬に手/髪が顔に大きくかかる。
- 解像度: 縦長ポートレート。Illustrious定番 832×1216 → Hires 2倍 1664×2432(2K前後)目安。
  See-Throughは center-padded to square で処理(resolution=1280基準)。重ければ一段下げる。
- 衣装違い(着替え)はポーズ・構図・表情を固定し衣装タグだけ差し替えて量産
  (「着替えても別人化しない」階層設計に対応)。
- プロンプトのたたき台は DESIGN.md 8章に既存。Claude Code はキャラ個性(ななさき あい=クール/
  たなまち かおる=明るい)に合わせて髪型・服・色のタグだけ足し、構図系タグは固定で維持すること。

### Open-LLM-VTuber への組み込み(Claude Code が編集を支援)
- 完成した model3.json 一式を C:\AI\Open-LLM-VTuber\live2d-models\<キャラ名>\ へ配置。
- model_dict.json に新エントリ追加(name/url/kScale 必須。emotionMap・tapMotions 任意だが
  emotionMap が無いと表情が動かない)。emotionMap のキーは persona_prompt の表情タグ
  ([neutral][anger][disgust][fear][joy][smirk][sadness][surprise])と完全一致させること。
  新モデルの Expressions(exp定義)の個数・並びに合わせてインデックスを割り当てる。
- 各キャラ yaml の live2d_model_name を、mao_pro から新モデルの name に差し替える。
  ※ここを差し替えるまでは mao_pro 共有のまま運用(段階移行)。
- defaultEmotion で初期表情を指定(透かし回避にも使える)。

### このフェーズの成功の見極め
技術的に動くことより「自分のキャラとして愛着がわき、また話しかけたくなるか」。
ガチャ要素のある工程(See-Through分解・原画生成)は複数回試す前提で気長に。

---

## Live2Dアバター制作の後に来る段階(従来計画・順序維持)

- 第2段階: 頭脳の振り分け(ローカル/クラウドのルーティング)+①(Batch APIでニュース
  要約→配信)。アバター制作完了後に着手。着手時にユーザーへ①の要件
  (対象ジャンル/配信先=読み上げのみかDiscord等にも投稿か/実行タイミング=定時か手動か)を
  ヒアリングしてから設計すること。
- 第3段階: 記憶層(Mem0等)導入、②③カレンダー連携、n8n配管。
- 第4段階: ④⑤(機密ローカル分析+育成)、MCP導入。
- 最終: 複数同時出演・掛け合い。

---

## 環境(実機・確定)

OS Windows、ユーザー名 sodis(半角)。ドライブ運用=プログラム系C/成果物・ポータブル・
ゲームD。C:\AI\ がAI親フォルダ、C:\AI\Models_Shared\ が共通モデル置き場。
GPU RTX 5070 Ti 16GB / RAM 64GB。Git 2.54 / FFmpeg 8.1.1 / uv 0.11.19 /
Python 3.10.20(.venv)導入済。
頭脳=LM Studio(CUDA内蔵、素のCUDA不要)。ガワ=Open-LLM-VTuber。声=Irodori-TTS-Server
(uv cu128 extra)+relay。ComfyUI 利用経験あり、Ollama は Docker 運用、CUDA管理は基本Docker側。

---

## この段階で触らないもの

①〜⑤の機能本体、カレンダー連携、n8n配管、中核記憶層(Mem0)、内蔵Letta。
アバター制作中は relay・conf.yaml の感情/TTS設定は安定運用のため不用意に変えない
(live2d_model_name の差し替えと model_dict.json 追記は除く)。

---

## 注意・申し送り

- 相談相手AI(および本指示書の前提知識)の知識は2026年1月末まで。Open-LLM-VTuber、
  Irodori-TTS-Server、See-Through、Cowork連携等は実装時に最新を再確認すること。
  (v5作成時に Open-LLM-VTuber の Live2D/character_settings ドキュメントと
   ComfyUI-See-Through の仕様・ベンチを確認済。)
- 機密情報の④は「クラウドに出さない」が出発点。崩さない。
- See-Through はガチャ要素あり。原画の正面・無重なりルールを守るほど分解品質が上がる。
