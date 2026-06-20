# パーソナルAIアシスタント 引き継ぎ書

最終更新: 2026-06-12(第4版 / handover_v4)
用途: 新しいセッションでAIに相談を再開するための現在地メモ。
      まずDESIGN.md(設計書)を読んでから、この文書で現在地を把握すること。

---

## このプロジェクトは何か(30秒サマリー)

メインPCに常駐するデスクトップAIアシスタントを作る。
アバター+Irodori-TTSで情緒豊かに会話。①情報収集要約 ②カレンダー
③日程サジェスト ④仕事履歴からの提案 ⑤蓄積による改善、の5機能。
クラウドAIは高度な判断のみ、機密はローカルLLM限定。詳細はDESIGN.md。

四本柱: 頭脳(判断) / ガワ(語り・見た目) / 記憶(蓄積) / 配管(n8n)。

着想の原点: 既製アプリ「Rinon Voice Lab」(他者作・利用者として体験)で
「LLM文章生成 + Irodori-TTSの感情制御(絵文字/VoiceDesignキャプション)」の
組み合わせを体感し、これを汎用アシスタントに展開したいと考えたのが発端。

---

## ★第1段階(最小構成)は到達済み★ ← v3の最大の更新点

2026-06-11、最小構成が実機で起動・会話成立まで確認できた。

確認できた事実(実機ログ・画面で確認済み):
- Open-LLM-VTuber が C:\AI\Open-LLM-VTuber に導入され、常駐起動できる
- Chromeで http://localhost:12393 を開き、サンプルキャラ(mao_pro)が表示・Connected
- LM Studio(OpenAI互換 localhost:1234)経由で会話が成立
- 使用モデル: google/gemma-4-12b(Q4_K_M, 7.56GB, マルチモーダル対応)
  実体は C:\AI\Models_Shared\LLM\... に配置(共通モデル置き場ルールに準拠)
- テキスト入力で応答が返る。ASR(音声認識)も稼働(ログでTranscribing確認)
- 声は標準のedge-ttsで発話まで確認(=動作確認は完了)

副次的な発見:
- このバージョンは標準で 'time' と 'ddg-search' のMCPツールを内蔵接続している
  (起動ログに ToolManager initialized with 4 OpenAI tools)。
  → 第4段階で設計予定だったMCPの一部経路がガワに最初から存在する。
    柱1のルーティングや④の機密分離を設計する際、この既存ツール経路の
    存在を念頭に置くこと。今は無効化等の対応は不要。
- gemma-4-12b は n_ctx_train=262144(26万トークン)と巨大コンテキスト。
  LM Studio側は現状8192で運用。必要なら拡張可。

未達(=次にやること):
- 声が好みでない(edge-tts)。Irodori-TTSへの差し替えが次の主目的。
- キャラ2人登録&切替(第1段階の必須項目だが、声の差し替えを優先する判断)

---

## ★第1.5段階(声の差し替え + 感情制御)も到達済み★ ← v4の最大の更新点

2026-06-12、声をIrodori-TTSに差し替え、絵文字による感情制御(声色)まで
実機で動作確認できた。第1.5段階の主目的は達成。

確認できた事実(実機で確認済み):
- TTSをedge-ttsからIrodori-TTS-Server(:8088, voice=nanasaki_ai_voice)へ差し替え完了。
  確保済みの参照音声で「好みの声」で喋るようになった。
- 感情制御の渡し方は「案C=TTS中継サーバー」を採用し、実装・検証・コミット済み。
  → LLMが本文に埋め込んだ感情絵文字を中継サーバーが正規化し、Irodoriが解釈する。
- 絵文字の挙動を実機確認: 許可外絵文字(🏊等)は読まれず無視、
  許可リストの感情絵文字(😭等)は読み上げられず声色制御として機能、
  三点リーダー(…)は「間」として保持される。

中継サーバー irodori-emotion-relay(別リポジトリ・非公開):
- 配置: C:\AI\irodori-emotion-relay。GitHub Sodis107/irodori-emotion-relay(private)。
- 構成: Open-LLM-VTuber(:12393) → 中継サーバー(:8099) → Irodori-TTS-Server(:8088)。
  conf.yamlのbase_urlを:8099に向けるだけで導入でき、本体は無改造。
- 役割: 音声のみ担当。本文から全絵文字を除去し、許可リストの最初の1個だけを
  文頭に付与。読み上げ本文が空のチャンク(絵文字のみ等)は204でスキップし、
  Irodoriの422エラーを防ぐ。Live2D表情制御には一切関与しない。
- 詳細は当該リポジトリの docs/operation.md(起動・運用手順)と
  docs/handover.md(設計背景・正規化仕様・移植元)を参照。二重管理を避けるため
  本文書では細部を持たず、ポインタのみとする。

未達(=第1.5段階の残り):
- Live2D表情制御([joy][smirk]等のブラケットタグ)が音声と連動して
  アバターの表情を動かしているかの最終確認(ignore_brackets: Trueで運用中)。
- キャラ2人登録&切替(第1段階の積み残し)。
- VoiceDesignキャプション制御は将来課題(現行500M-v3はcaption非対応のため見送り)。

---

## 今どこまで決まったか(確定事項)

【全体】
- 四本柱+星形(n8nハブ)構成で確定
- 接続はWebhook/REST APIから始め、④でMCPを導入
- n8nは配管役。判断はさせない。OpenClawは当面不採用

【環境(実機・確定)】
- OS: Windows。ユーザー名 sodis(半角=パス問題なし)
- ドライブ運用方針: プログラム系=C、成果物/ポータブル/ゲーム=D
  - C: 空き3.15TB(3.63TB)。本プロジェクト本体はここ
  - C:\AI\ をAI関連の親フォルダに。C:\AI\Models_Shared\ を共通モデル置き場に
- 下準備ツール導入済: Git 2.54 / FFmpeg 8.1.1(Gyan.FFmpeg) / uv 0.11.19
- Python 3.10.20 が .venv で使用(推奨レンジ>=3.10,<3.13に適合)

【頭脳】
- ローカル実行はLM Studio(ネイティブ導入済)。OpenAI互換 localhost:1234 で稼働確認済
- 常用モデル: google/gemma-4-12b(日本語の語りが滑らか=語り役向き)
- モデル比較の指針(2026-01時点の調査):
  - 日本語×アシスタント万能型は Qwen3-14B(Q4_K_M)が有力。Apache 2.0、
    Qwen2.5-32B相当の性能を16GBで動かせる。賢さ・指示追従・要約向き。
  - 情緒・口調はGemma系が出やすい。→「裏方処理=Qwen、語り=Gemma」の住み分けが
    設計(中身は共有、口調はキャラ別)と噛み合う。
  - ロールプレイ特化のFTモデルはHugging Faceに多数あるが新陳代謝が速く玉石混交。
    実機で同一キャラ設定を喋らせ比べて好みで選ぶのが確実。
- RTX 5070 Ti 16GB。LM StudioはCUDA内蔵で素のCUDA不要

【ガワ】
- Open-LLM-VTuber採用・導入済。Chrome推奨
- conf.yaml は config_templates\conf.default.yaml をコピーして作成済
- デフォルトキャラ(mao_pro)は捨てキャラ扱い。名前修正等は不要と判断
- 日本語化: conf.yaml の persona_prompt を日本語で書き、
  「必ず日本語で応答」を明記すれば日本語で話す(実機で確認済)

【声(Irodori-TTS)】← v3で仕様を精査(下記「次にやること」に詳細)
- TTSはIrodori-TTS。Irodori-TTS-Server(OpenAI互換)を別プロセスで立てて接続する方針
- 声の当て(参照音声)はすでに確保済み
- 既存のIrodori-TTS環境(Irodoriフォルダ/.venv/参照音声)がPCに残存。再利用可能
  ※ただしRinon Voice Labが内部で使っていたものとIrodori-TTS-Serverは別物の可能性。
    モデル/参照音声は使い回せるが、サーバーの皮は今回用に立てる想定。
- キャラ分け = リファレンス音声 or Speaker Inversion(固定)
  + VoiceDesign/絵文字(可変の気分)

【記憶】
- 記憶3分類(ユーザー記憶/事実=共有、会話履歴=キャラ別)を確定
- 機密(報告書・名簿)はローカルLLM限定、クラウドには匿名化した問いのみ
- 中核記憶はMem0等で自前設計。内蔵Letta長期記憶はv1.2.0で復活済だが
  最小構成ではオフ維持(実機でも内蔵Lettaは未使用)

【キャラ設計】
- キャラと衣装(気分)は階層を分ける(着替えても別人化しない)
- 提案は「中身は共有、口調はキャラ別」の二段構え

【機能分担】
- ②③はCowork等が素材生成→ガワが読み上げ→Discordに詳細投稿
- ④⑤は「会話でフィードバックを溜めて育てる」育成型

【アバター/Live2D】
- 最小構成は既成モデル(現状はmao_pro)。オリジナル化は後段(愛着フェーズ)
- パイプライン・原画ルールはDESIGN.md 8章

---

## 次にやること(更新: 第1.5段階の声+感情制御は達成済み)

声の差し替えと絵文字による感情制御(声色)は達成済み(上の到達済み節を参照)。
次セッションの実作業は以下の3点に絞られる:
  1. Live2D表情制御の連動確認(LLMの感情キーワード→exp切替が動くか実機で見る)
  2. 最初の2キャラの人物像を決めて登録・切替(語り役Gemma系/声=確保済み参照音声)
  3. それが固まったら第2段階(頭脳の振り分け+①ニュース要約配信)へ

以下「Irodori-TTS-Server のAPI仕様」「Open-LLM-VTuber側のTTS接続」「作業順」は
第1.5段階の調査・実装記録として保持する(案Cの中継サーバーで決着済み)。

### Irodori-TTS-Server のAPI仕様(達成済み・記録として保持)
リポジトリ: github.com/Aratako/Irodori-TTS-Server(MIT)
対象モデル: Aratako/Irodori-TTS-500M-v3(初回ロード時にHFから自動DL)
- OpenAI互換エンドポイント: POST /v1/audio/speech
- ヘルスチェック: GET /health(モデルはロードしない) / GET /v1/models
- 既定ポート: 8088(IRODORI_PORTで変更可)
- 導入: git clone → uv sync --extra cu128 → cp .env.example .env
- 起動: uv run python -m irodori_openai_tts --host 0.0.0.0 --port 8088
- 参照音声: voices/ にwav等を置くとファイル名(stem)がvoice IDになる。
  voices.json でID↔ファイルの対応付けも可。.pt/.pth の潜在表現も可
  → 確保済みの参照音声をこの voices/ に置けば声が当たる
- response_format: wav/mp3/flac/opus/aac/pcm(圧縮形式はFFmpeg要)
- リクエスト主要フィールド: model("irodori-tts"), input(本文), voice, speed(0.25〜4.0)
- 感情/演技の制御ポイント(重要):
  * 絵文字スタイル制御 = input本文に感情絵文字を埋め込む(Irodori-TTS本体機能)
  * VoiceDesignキャプション = 演技指示("優しく朗らかな日本語アニメ声"等)
  * irodori 拡張オブジェクトで num_steps / cfg_scale_text / cfg_scale_speaker /
    seed / lora_adapter / t_schedule_mode 等を細かく指定可能
- 同時実行は既定1件(IRODORI_MAX_CONCURRENT_SYNTHESIS=1)。順次処理
- ストリーミング: stream_format:"sse" で chunk単位のSSE受信可

### Open-LLM-VTuber 側のTTS接続(達成済み・記録として保持)
- conf.yaml の tts_model を切り替えて使う(例: edge_tts, sherpa_onnx, gpt_sovits...)
- Irodori-TTS-Server はOpenAI互換TTSなので、OpenAI互換TTSとして繋ぐのが筋。
- ★未確認の要注意点(実装時に必ず検証):
  Open-LLM-VTuberの標準TTS連携が「input本文に絵文字を含めてそのまま送るか」
  「irodori拡張オブジェクトやVoiceDesignキャプションを渡せるか」は
  ドキュメント上で確証が取れていない。標準連携だと
  「voice指定+本文送信」までは確実だが、感情制御の細かい引数を
  渡せない可能性がある。
  → 切り分け方針:
    (A) まず素直に接続し「好みの声で喋る」状態を達成(感情は後)
    (B) 絵文字を本文に含めて送れるか試す(本文経由なら標準連携でも通る公算)
    (C) VoiceDesignキャプションやirodori拡張が標準連携で渡せないなら、
        n8n/ローカルスクリプトを間に挟む「TTS中継」を作る案を検討
        (Rinon Voice Labが内部wrapperでcaption/emojiを渡していたのと同じ発想)
    → 【決着・2026-06-12】案Cを採用。絵文字は本文経由で送れることを確認(B成立)。
      ただし許可外絵文字の異音と絵文字のみチャンクの422問題があったため、
      中継サーバー irodori-emotion-relay で正規化して解決。VoiceDesignキャプションは
      現行モデルが非対応のため未着手(将来課題)。

### 作業順(達成済み・記録として保持)
1. Irodori-TTS-Server を git clone & uv sync(別フォルダ。C:\AI\Irodori-TTS-Server 等)
   - 既存Irodoriのモデル/参照音声を流用できるか確認(IRODORI_CHECKPOINT等)
2. サーバー起動 → curl http://localhost:8088/health と /v1/audio/speech で
   単体で声が出るか確認(確保済み参照音声をvoices/に置く)
3. VRAM実測(LM Studio gemma-4-12b + Irodori-TTS 500M の同時稼働)
4. Open-LLM-VTuber の conf.yaml をIrodori-TTS-Serverに向ける → まず素の声を出す(A)
5. persona_promptに「感情絵文字を台詞に添える」「文末に表情キーワード」を組込み、
   声色(絵文字)と表情の両方を動かす(B)
6. キャプション制御が必要なら中継方式(C)を検討

---

## この段階で触らないもの
- ①〜⑤の機能本体、カレンダー連携、n8n配管、中核記憶層(Mem0)、
  内蔵Letta、Live2Dの自作 は全部後回し
- 成功の見極め: 技術的に動くことより「好みの声で、また話しかけたくなるか」

---

## 未決・これから詰める論点
- Live2D表情制御([joy][smirk]等)が音声と連動して表情を動かすかの実機確認
- VoiceDesignキャプション制御(600M-VoiceDesign系への移行を含む将来課題)
- VRAM配分の実測(gemma-4-12b + Irodori-TTS 500M 同時)
- 「最初の2キャラの人物像(名前・性格・口調・声の割当)」を軽く決める
  → 語り役にGemma系 or Qwen3、声に確保済み参照音声を割当、の構想
- ④で使う「仕事の履歴」の現状の形(報告書形式/名簿仕様/AI用IDの作り方)← 未ヒアリング
- Cowork等のカレンダー連携/定時実行の最新対応状況(第2〜3段階の実装直前に確認)
- 繋ぎ目の「データの形」の具体定義(第3段階の配管前)

---

## 相談を再開するときの一言テンプレ
「DESIGN.mdとhandover_v4を添付します。第1段階(最小構成)と第1.5段階(声の差し替え
 +絵文字による感情制御)は到達済みで、Open-LLM-VTuber + LM Studio(gemma-4-12b)+
 Irodori-TTS(:8088, 中継サーバー:8099経由)で情緒のある日本語会話まで動いています。
 今回は『次にやること』=Live2D表情連動の確認 / 最初の2キャラ登録&切替、を詰めたいです。
 OSはWindows。中継サーバー irodori-emotion-relay は別リポジトリで運用中です。」
 (↑論点は適宜差し替え)

---

## 注意・申し送り
- 相談相手AIの知識は2026年1月末まで。Open-LLM-VTuber、Irodori-TTS/Server、
  Coworkの連携対応、See-Through等は実装時に最新を再確認すること。
  (v3作成時にOpen-LLM-VTuberドキュメントとIrodori-TTS-Server仕様は確認済。
   v4で中継サーバーによる感情制御まで実機確認)
- 機密情報の④は「クラウドに出さない」が出発点。ここを崩さない。
- ホストのCUDA環境はDocker管理方針を尊重。最小構成では素のCUDA不要(達成済)。
- Irodori-TTS-Serverはuvでcu128 extraを使う。FFmpeg必須(導入済)。
