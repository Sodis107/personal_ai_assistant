# プロジェクト全体 引き継ぎ書（進行用）

> プロジェクト全体の進行用引き継ぎ。今回セッションの成果を反映。

---

## 1. パイプライン全体像（確定版）

```
原画生成(ComfyUI) → See-Through分解(PSD化) → GIMP補正 → Cubismリギング → SDK4.0書き出し → Open-LLM-VTuber組み込み
```

の5段階。1体目「ななさき あい」で全段階を通し、実機で口パク+まばたき動作まで確認済み。

---

## 2. 今回セッションの確定事項（設計書/旧handoverへの反映が必要な訂正）

- **【pixi-live2d-display-lipsyncpatch】** ライブラリ自体はCubism2.1も対応するが、Open-LLM-VTuber構成上はCubism3-5のみ。表記は「(構成上)Cubism3-5対応・Cubism2非対応」が正確。書き出しは4.0で行う
- **【See-Throughのノード構成】** 公式READMEの「Decompose」ノードは存在しない。実際は `GenerateLayers → GenerateDepth → PostProcess` の3段階。
  - パラメータ分散: `resolution`/`steps`→GenerateLayers, `resolution_depth`→GenerateDepth, `tblr_split`→PostProcess, `cache_tag_embeds`/`group_offload`/`auto_download`→Loadノード
- **【処理時間】** 設計書の「約30分」は過大。実測は初回(モデル自動DL含む)で約466秒(約7分46秒)、ベンチ上は約138秒。次回以降はDL分が除かれ数分オーダー
- **【VRAM実測】** RTX 5070 Ti 16GB、resolution1280/steps30/group_offload OFFでピーク約13.7GB(head diffusion時)。約2GBの余裕で安定動作
  - → OOM時の調整順: `resolution_depth=720` → `resolution=1024` → `group_offload=true`(2-3倍遅い)
- **【group_offload遅延】** 実測2.8倍(385秒)。「最大約2.8倍程度」と表記

---

## 3. 環境情報

- ComfyUI v0.23.0 / Linux(WSL2) / Python 3.13 / PyTorch 2.12.0+cu130
- GPU: RTX 5070 Ti 16GB / RAM 48GB
- ComfyUI-See-through 導入済み(git clone, 依存satisfied)
- seethrough-basic.json: `user/default/workflows/` に配置、解像度1280に変更済み
- HFキャッシュ: `c:\AI\HF_Cache` (LayerDiff: seethroughv0.0.2_layerdiff3d, Marigold: seethroughv0.0.1_marigold)
- 再起動は `docker restart comfyui` または ComfyUI-Manager Restart

---

## 4. 進行中の課題

- LoRA影響でジャケット閉じ画像が作れない問題の恒久対策検討（重み調整 / インペイントマスク / 別LoRA / ジャケット無し体を別分解して重ねる、等）
- 最終的な手直し範囲の確定

---

## 5. 次のアクション候補

- **★本線（第2段階）復帰: ①ニュース機能の実装** → [news_feature_handover_v2.md](news_feature_handover_v2.md) 参照
  - アバター制作はまばたき・口パク確認で一旦完了。本線復帰後の最初の成果物。
  - 要件・実装方針（FreshRSS+n8n+LM Studio）確定済み。次工程=n8nテンプレート取り寄せ→改造。
- **A)** ななさき あいの作り込み継続（顔角度追従→物理→表情）→ [avatar_handover_nanasaki_ai.md](avatar_handover_nanasaki_ai.md) 参照
- **B)** LoRAジャケット問題の恒久対策を実装＋テスト
- **C)** 2体目（例: たなまち かおる）への横展開
  - → 横展開時は「Live2D前提・動かしやすい原画のプロンプト設計指針」を先に整備すると手戻りが減る

---

## 6. 知見メモ（横展開で活かす）

- **「動かす逃げ代を絵に仕込む」設計が重要。**
  - 口は開き口素材を用意して上唇/下唇/口内に分割
  - 髪は生え際奥に余白
  - 首は奥に伸ばす
  - まぶたは閉じ時に白目/虹彩を覆える余白を持たせる
- 原画段階で: パーツ大きめ/線明快/陰影フラット寄り/前髪が目にかからない構図 を狙うとリギングが楽。リアル寄り・描き込み過多・複雑陰影はLive2D用途では避ける
