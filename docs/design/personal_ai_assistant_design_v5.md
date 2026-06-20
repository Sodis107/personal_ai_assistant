# パーソナルAIアシスタント 設計書 第5版(抜粋・更新章のみ)

最終更新: 2026-06-13(第5版)
ステータス: 第1段階・第1.5段階 完全到達。次の大作業=Live2Dオリジナルアバター制作
            (第2段階の前に差し込み)。その後 第2段階(頭脳振り分け+①)へ。

注: 第1〜4版の本文(0章目的〜7章HW、9〜12章)は内容据え置き。第5版の変更は
    (a) 進行順序に「Live2Dアバター制作フェーズ」を第2段階の前へ正式に挿入、
    (b) 8章アバターパイプラインを See-Through 最新仕様で精緻化、
    (c) 9章ロードマップの更新、の3点。以下に差分章のみ記す。

---

## 8章(改訂) アバター(Live2D)制作パイプライン ── 次の大作業として前倒し

### 位置づけの変更
従来「後段の愛着フェーズ」としていたオリジナルLive2D化を、第2段階(機能拡張)の前に
前倒しする。理由はユーザーのモチベーション設計: 機能を増やす前にキャラのガワを完成させ、
「自分のアシスタント」としての愛着を確立する。最小構成のmao_proから、ななさき あい・
たなまち かおる各々のオリジナルモデルへ移行する。

### キャラと衣装(気分)は階層を分ける(再掲・維持)
キャラ単位=名前/性格/口調/声/専用履歴/モデル本体。衣装(気分)単位=見た目画像のみ。
原画の衣装違いは「ポーズ・構図・表情を固定、衣装タグだけ差し替え」で量産。

### パイプライン(4工程・See-Through最新仕様反映)
1. 原画生成: ComfyUI(Illustrious系)。正面・無表情・腕を下ろした立ち姿。縦長2K前後。
2. レイヤー分割: ComfyUI-See-Through(jtydhr88版, MIT。研究本体 shitagaki-lab/see-through、
   論文 arxiv:2602.03749, SIGGRAPH 2026 conditionally accepted)。単一原画→最大24枚の
   セマンティック透過レイヤー(髪前/後・顔・虹彩・目左右・服・装飾等)。Marigold深度で
   描画順を自動決定。PSDはブラウザ(ag-psd)でDL、深度PSDも別出力可。
   - 導入: ComfyUI/custom_nodes に git clone → pip install -r requirements.txt → 再起動。
     追加依存は diffusers/accelerate/opencv-python/scikit-learn の4つのみ。
   - モデル: 初回HF自動DL(LayerDiff + Marigold)。ComfyUI/models/SeeThrough/ に手動配置可、
     auto_download=false でオフライン強制可。
   - ノード構成(訂正): 公式READMEにある「Decompose」単一ノードは実在しない。実際は
     GenerateLayers → GenerateDepth → PostProcess の3段階で構成する。パラメータの分散先は
     以下の通り:
       * resolution / steps        → GenerateLayers
       * resolution_depth          → GenerateDepth
       * tblr_split                → PostProcess
       * cache_tag_embeds / group_offload / auto_download → Loadノード
   - 性能(実測訂正): 旧版の「約30分」表記は撤回(過大見積り)。実測は初回(モデル自動DL含む)で
     約466秒(約7分46秒)。公式ベンチ相当は約138秒(RTX5090,1280,steps30,offloadOFF。最小VRAM約16GB、
     5070 Ti 16GBはこの最小VRAMに合致)。次回以降はDL分が除かれ数分オーダー。
   - VRAM実測: RTX 5070 Ti 16GB / resolution1280 / steps30 / group_offload OFF で
     ピーク約13.7GB(head diffusion時)、約2GBの余裕で安定動作。
   - 低VRAM対策の順序: cache_tag_embeds(既定ON)→ resolution_depth=720 → resolution=1024 →
     最終手段 group_offload=true(実測2.8倍遅=385秒、最大約2.8倍程度。peak約0.2GB)。
3. 加筆修正: GIMP等。隠れ部分はSee-Throughが推測生成するがガチャ要素あり、複数回試す前提。
4. リギング: Live2D Cubism(無料FREE版可)。書き出しは SDK 4.0 / moc3 4.0 で行う(安定)。
   pixi-live2d-display-lipsyncpatch ライブラリ自体は Cubism2.1 も対応するが、
   Open-LLM-VTuber 構成上は Cubism3〜5 のみ利用(構成上 Cubism2 非対応)。
   - EyeBlink/LipSync グループ(重要・実機で判明): model3.json の Groups に "EyeBlink" グループ
     ({"Target":"Parameter","Name":"EyeBlink","Ids":["ParamEyeLOpen","ParamEyeROpen"]}) が
     無いと自動まばたきが機能しない。口パクは LipSync グループが無くても ParamMouthOpenY
     フォールバックで動くが、まばたきにはフォールバックが無い。
     恒久対策: Cubism側で目の開閉を EyeBlink グループ、口の開閉を LipSync グループに正しく
     割り当ててから書き出せば、Groups が自動的に含まれ手動追記が不要になる。

### 原画生成のルール(超重要・分解品質を左右)
正面向き必須(斜め厳禁)。無表情の基本顔。パーツを重ねない(腕は体の横、Tポーズ不要、
手を顔・腰・前に置かない、髪が顔に大きくかからない)。縦長832×1216→Hires2倍1664×2432目安。
プロンプトたたき台は従来章のものを維持。キャラ個性は髪型・服・色タグの追加で表現し、
構図系タグ(front view/arms at sides/expressionless等)は固定で維持する。

「動かす前提の原画設計」(1体目の実作で確立): Live2Dは平面を変形させるため、変形の逃げ代を
絵に仕込む設計が重要。具体的には ── 口は開き口素材を用意し上唇/下唇/口内に分割、髪は生え際
奥に余白、首は奥に伸ばす、まぶたは閉じ時に白目/虹彩を覆える余白を持たせる。原画段階の狙いは
パーツ大きめ/線明快/陰影フラット寄り/前髪が目にかからない構図。リアル寄り・描き込み過多・
複雑陰影はLive2D用途では破綻しやすく避ける。

### Open-LLM-VTuberへの組み込み
完成model3.json一式を live2d-models/<キャラ名>/ へ配置 → model_dict.json に
name/url/kScale(必須)+emotionMap/tapMotions(任意)を追記 → 各キャラ yaml の
live2d_model_name を新モデル名へ差し替え。emotionMap のキーは persona_prompt の表情タグ
8種と完全一致必須。新モデルの Expressions の個数・並びに合わせてインデックス割当。
defaultEmotion で初期表情指定(透かし回避にも有効)。差し替え前は mao_pro 共有のまま段階移行。

### 成功の見極め
技術的稼働より「自分のキャラとして愛着がわくか」。ガチャ工程は気長に複数回。

---

## 9章(改訂) 段階的な進め方

- 第1段階(最小構成): ★完全到達(2026-06-11)★
- 第1.5段階(声+感情制御): ★完全到達(2026-06-13でクローズ)★
  - 達成: Irodori-TTS差し替え+絵文字感情制御(中継relay/案C)、Live2D表情連動の実機確認、
    キャラ2人(ななさき あい昇格+たなまち かおる追加)の登録&切替+voice透過の実機確認。
  - VoiceDesignキャプションは将来課題のまま(現行500M-v3非対応)。
- ★アバター制作フェーズ(新設・第2段階の前): ななさき あい・たなまち かおるのオリジナルLive2D化。
  ComfyUI原画→See-Through分解→GIMP→Live2D Cubism→Open-LLM-VTuber組み込み。
  Claude Codeは導入・WF準備・プロンプト調整・組み込み編集を支援、モデリングはユーザー手作業。
  成功の見極め=愛着がわくか。
- 第2段階: 頭脳の振り分け+①(Batch APIニュース要約→配信)。着手時に①要件をヒアリング。
- 第3段階: 記憶層(Mem0)導入、②③カレンダー連携、n8n配管。
- 第4段階: ④⑤(機密ローカル分析+育成)、MCP導入。
- 最終: 複数同時出演・掛け合い。
