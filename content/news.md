<!--
お知らせの書き方（このファイルを編集して保存するだけで、1〜2分後にサイトへ反映されます）

・1件は「## 日付 | 種類」の行から、次の「##」の手前まで。新しいものを上に書く。
・見出しの次の1行目 = タイトル、2行目以降 = 本文（本文は省略可）。
・リンクだけの行はボタン風のリンク列になる。書き方は [表示する文字](https://...)
・「---en---」の行から下は英語ページ用。1行目 = 英語タイトル、以降 = 英語本文。
  「---en---」ごと省略すると、その件は英語ページには出ません。
・動画を付けるときは1行で ![動画の説明](images/ファイル名.mp4)。同じ名前の .webp を再生前の画像に使う。
・種類の例: Preprint / Release / Grant / Appointment / Paper / Talk / Award
・この囲み（<!- - から - ->）の中はサイトに表示されません。
-->

## 2026.12 | Preprint
3D smFISH の画像解析に関するプレプリントを公開しました
9月に公開した GPU 版 Dark sectioning の続報です。広視野顕微鏡の 3D smFISH 画像で、背景除去が何をしているかを検証しました。
元の計算式では明るい輝点が約2.7倍に強調されますが、新しい線形モードでは1.09倍に収まります。また、輝点を見つけるだけなら背景除去は必要ありません。シミュレーションで学習した autoSpot3D が、手動ラベルなしで生画像から直接検出します。
検出後に残る閾値の目視判断を、画像を外部に送らないローカル LLM で自動化する流れも検証しています。
![3D smFISH の生画像、背景除去、autoSpot3D による輝点検出、ローカル LLM による閾値選択を順に示す動画](images/smfish3d.mp4)
[プレプリント（bioRxiv）](https://biorxiv.org/content/10.64898/2026.12.21.775952v1)
---en---
New preprint on quantitative 3D smFISH image analysis
A follow-up to our September release of Dark sectioning on the GPU. We asked what background removal actually does to widefield 3D smFISH images.
The original formula exaggerates bright spots about 2.7×; our new linear mode brings this down to 1.09×. Finding spots, however, needs no background removal: autoSpot3D, trained on simulations with no manual labels, detects them directly in raw stacks.
We are also testing a local multimodal LLM that chooses the counting threshold on the same workstation, so no images leave it.
![Video: raw 3D smFISH stack, background removal, spot detection with autoSpot3D, and threshold selection by a local LLM](images/smfish3d.mp4)
[Preprint (bioRxiv)](https://biorxiv.org/content/10.64898/2026.12.21.775952v1)

## 2026.12 | Grant
JST BOOST 次世代AI人材育成プログラム（若手研究者支援）に採択されました
課題名：ライブオミクスによる肺がん細胞状態予測AI
---en---
Selected for JST BOOST, the Next-Generation AI Talent program for early-career researchers
Project: AI for predicting lung cancer cell states from live omics.

## 2026.09 | Release
背景除去ツール darksec を公開しました
広視野画像から焦点外の背景を除去する Dark sectioning（Cao et al., *Nature Methods* 2025）の GPU 実装です。アルゴリズムは原著のもので、出力が原著実装と一致することを確認したうえで約30倍高速化しました。あわせて、画像ごとの正規化をデータセット×チャンネル単位の較正に置き換え、実験内のすべての画像が同じ変換を受けるようにしています。
[GitHub](https://github.com/hirohishi/darksec) [DOI 10.5281/zenodo.22782788](https://doi.org/10.5281/zenodo.22782788)
---en---
Released darksec
A GPU implementation of Dark sectioning (Cao et al., *Nature Methods* 2025) for removing out-of-focus background from widefield images. The algorithm is the published one: darksec reproduces its output and runs about 30× faster, and replaces the per-image normalisation with a single calibration per dataset and channel, so that every image in an experiment receives the same transform.
[GitHub](https://github.com/hirohishi/darksec) [DOI 10.5281/zenodo.22782788](https://doi.org/10.5281/zenodo.22782788)

## 2026.06 | Grant
獨協医科大学 研究助成金（共同研究）に採択されました
課題名：腎がんを起点とした癌化と細胞老化の運命分岐ダイナミクスの解明
---en---
Awarded a Dokkyo Medical University Research Grant (collaborative)
Project: fate-branching dynamics of transformation and cellular senescence originating from renal cancer.

## 2026.01 | Appointment
獨協医科大学 医学部 ゲノム医科学講座に学内准教授として着任しました
---en---
Appointed Associate Professor, Department of Medical Genome Science, Dokkyo Medical University
