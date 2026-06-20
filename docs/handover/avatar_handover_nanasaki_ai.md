# アバター制作引き継ぎ書 — ななさき あい

> アバター制作専用の引き継ぎ書。別セッションで「ななさき あい」の作り込みを継続するための資料。

---

## 1. キャラ概要

- **キャラ名**: ななさき あい
- **用途**: Open-LLM-VTuber 用オリジナル Live2D アバター
- **現在の到達点**: 第1段階(原画生成)と第2段階(See-Through分解)完了、Cubismで口パク(ParamMouthOpenY)・まばたき(ParamEyeLOpen/ParamEyeROpen)実装済み、Open-LLM-VTuber実機で口パク+まばたき動作確認済み = **「初版完成」**

---

## 2. ファイルの所在

- **原画ワークフロー**: full-quality-workflow-v2 (テキストプロンプト主導版)
- **作業フォルダ**: `D:\avatar\ななさき あい\` 配下
  - `01_原画` / `02_psd` / `03_gimp` / `04_cubism` / `05_export`
- **Cubismプロジェクト**: `D:\avatar\ななさき あい\04_cubism\*.cmo3`
- **書き出し先**: `05_export` 配下
- **実機配置先**: `C:\AI\Open-LLM-VTuber\live2d-models\nanasaki_ai\`
- **実機モデルファイル名**: `nanasaki_2.model3.json` (旧 `seethrough_20260616_104808_7fac692a` から変更済み)

---

## 3. リギングで実装済みの内容

- **口の開閉**: ParamMouthOpenY。元が閉じ口素材だったため、ComfyUIで開き口PSDを別途生成し、GIMPで上唇/下唇/口内の3レイヤーに分割して差し替え済み
- **まばたき**: ParamEyeLOpen / ParamEyeROpen。左右独立して2点キー(0=閉/1=開)を登録済み
  - ※Live2Dの左右はキャラ本人視点。**画面左側=キャラの右目(`*-r`)、画面右側=キャラの左目(`*-l`)**
- **首(neck)**: 顔角度で顎下に隙間が出る問題は、PSD側で首を描き足してつなげる対応済み

---

## 4. 重要な技術メモ（ハマりどころ）

### 【まばたきが実機で動かない問題の根本原因】

model3.json に Groups セクションの `"EyeBlink"` グループが無いと CubismEyeBlink が機能しない。口パクは LipSync グループが無くても ParamMouthOpenY フォールバックで動くが、**まばたきにはフォールバックが無い**。

- **解決済み**: model3.json の Groups に以下を追加
  ```json
  {"Target":"Parameter","Name":"EyeBlink","Ids":["ParamEyeLOpen","ParamEyeROpen"]}
  ```
- **恒久対策**: Cubism側で目の開閉をEyeBlinkグループ、口の開閉をLipSyncグループに正しく割り当てておけば、再エクスポート時にGroupsが自動で含まれ手動追記が不要になる

### その他

- 書き出しは必ず **SDK 4.0 / moc3 4.0**（Open-LLM-VTuberのpixi-live2d-display-lipsyncpatchが対応、Cubism2非対応）
- PSDで素材を更新したら、**書き出し前にテクスチャアトラスを再生成すること**（忘れると古い素材が書き出される）
- See-Throughの隠れ基底レイヤー（首・後ろ髪など）は単体だと不自然に見えるが正常。上のレイヤーで隠れるため修正不要

---

## 5. 未実装・今後の作り込み候補（優先順）

1. **顔角度 X/Y/Z への追従（首・体・髪）** — 会話の自然さが大きく上がる
2. **髪の物理演算（physics3.json）** — 止め絵感が減る
3. **8感情の表情差分**（neutral/anger/disgust/fear/joy/smirk/sadness/surprise）
   - → emotionMapと連動。neutral/joy/smirk等の「キャラが立つ」3-4個を先に作る割り切り推奨
4. **視線追従・呼吸（ParamBreath）など細部**

※深追いは沼。会話用途では 1-2 を入れた時点で費用対効果が高い。

---

## 6. emotionMap設計メモ（表情実装時に使用）

- **8キー**: neutral, anger, disgust, fear, joy, smirk, sadness, surprise
- 複数キーを同一表情インデックスに割り当て可
- Cubismで作るExpression名をキーと同名にすると model_dict.json の文字列マッピングが楽
- **流用案**: anger→smirk変形, disgust→anger, fear→surprise/sadness

---

## 7. 既知の課題

- **LoRAの影響が強く「ジャケットを閉じた」原画が生成できない**
  - → 現状は開襟のまま進行。ジャケット内部はGIMP補正 or 別途対応が必要
  - → 将来ジャケット開閉/脱衣表現が必要なら、ジャケット無しの体を別分解して重ねる手法が有効
