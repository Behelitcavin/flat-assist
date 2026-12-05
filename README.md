<div align="center">

<img src="docs/assets/icon.png" width="108" alt="Flat Assist Icon" />

# Flat Assist

**線画から下塗り・パーツ分けを作る、完全非AI・ローカル実行ツール**  
**선화에서 밑색·파츠 분할을 만드는 100% 비AI 로컬 도구**  
**100% Non-AI Local Base-Mask & Flat-Coloring Tool for Line Art**

![Windows](https://img.shields.io/badge/Windows-64bit-4f8cff?style=flat-square)
![No AI Inside](https://img.shields.io/badge/AI%20Inside-0%25%20Pure%20CV-22c55e?style=flat-square)
![Offline](https://img.shields.io/badge/Offline-100%25%20Local-64748b?style=flat-square)
![Languages](https://img.shields.io/badge/UI-日本語%20%7C%20한국어%20%7C%20EN-a855f7?style=flat-square)

[**🌐 Download Page**](https://behelitcavin.github.io/flat-assist/) · [**⬇️ Latest Release (`FlatAssist.exe`)**](https://github.com/Behelitcavin/flat-assist/releases/latest)

[**日本語**](#-日本語) · [**한국어**](#-한국어) · [**English**](#-english)

</div>

---

> [!IMPORTANT]
> **バイナリ配布専用リポジトリ / 실행 파일 배포 전용 저장소 / Binary Release Repository**  
> 本リポジトリでは Windows 向け単体実行ファイル（`FlatAssist.exe`）のみを [Releases](https://github.com/Behelitcavin/flat-assist/releases/latest) にて配布しています。ソースコードは公開していません。  
> 이 저장소는 Windows 단일 실행 파일(`FlatAssist.exe`)만 [Releases](https://github.com/Behelitcavin/flat-assist/releases/latest)에서 배포합니다.

---

## 🇯🇵 日本語

### 制作にあたって（AI と創作に対する考え方）

**このツールは開発の過程で AI（Gemini・Codex・Claude Code）の力を借りて制作しましたが、ツール本体には AI モデル・生成 AI・外部学習データは一切使用していません。**  
線画の解析・隙間閉じ・下塗りマスク生成はすべて従来の画像処理と幾何アルゴリズム（OpenCV / SciPy / NumPy）のみで動作し、100% オフライン・ローカル環境で完結します。原稿が外部サーバーへ送信されることも、元の線画が書き換えられることもありません。

> 技術の進歩は、創作者を苦しめるものではなく、創作者がより快適に創作できるよう支える方向にも使われるべきだと考えています。AI も例外ではありません。  
> AI がこれほど創作者にストレスを与えているのなら、誰かがそのストレスを減らすべきであり、まったく無関係な誰かではなく、当然その責任も AI が負って減らしていくべきだという思いで作っています。  
> 技術と AI が創作者を助けるために使われるよう、自分にできることを続けていきます。  
> — **Behelit（ベヘリト）** · [制作者の考え方（note）](https://note.com/haiouno_tamago/n/n646c2484ec9d)

### 主な特徴
- **AI ゼロ・完全ローカル**: 生成 AI や学習済みモデルは不使用。原稿データを外部送信しません。
- **「背景選択 → 反転」方式の下塗り**: CLIP STUDIO PAINT（クリスタ）での定番手順と同じ仕組みで、線の下に白い隙間を残さず下塗り（`BASE MASK`）を作成します。
- **元線画を一切汚さない**: 隙間閉じ用の補助線や `せき止め線` は計算専用であり、書き出す `LINE ART` には描き込みません。
- **クリスタとの高い親和性**: `.clip` / `.png` / `.psd` をドラッグ＆ドロップで読み込み、4レイヤー PSD（`LINE ART / PARTS / BASE MASK / PAPER`、クリッピング設定済み）や透過 PNG として書き出せます。
- **日・韓・英 3言語対応**: OS 言語を自動判定し、画面右上のボタンからいつでも切り替え可能です。

### 使い方（3ステップ）
1. [Releases](https://github.com/Behelitcavin/flat-assist/releases/latest) から **`FlatAssist.exe`** をダウンロードして起動（インストール不要）
2. 線画ファイル（`.clip` / `.png` / `.psd` 等）をウィンドウにドラッグ＆ドロップ
3. 必要に応じて **背景クリック（`G`）** で腕や足の間の抜きを指定したり、**せき止め線（`L`）** で開いた隙間を塞ぎ、**PSD / PNG を保存**

---

## 🇰🇷 한국어

### 제작 철학 (AI와 창작에 대한 생각)

**이 도구는 개발 과정에서 AI(Gemini · Codex · Claude Code)의 도움을 받아 만들었지만, 툴 자체에는 AI 모델·생성형 AI·외부 학습 데이터가 단 1%도 사용되지 않습니다.**  
선화 인식, 틈 닫기, 밑색판 생성은 모두 전통적인 영상처리와 기하 알고리즘(OpenCV / SciPy / NumPy)만으로 동작하며 100% 오프라인 로컬 환경에서 실행됩니다. 원고가 외부 서버로 전송되거나 원본 선화가 변형되는 일은 절대 없습니다.

> 기술의 발전은 창작자를 고통스럽게 하는 것이 아니라, 창작자가 더 편하게 창작할 수 있도록 돕는 방향으로도 쓰여야 합니다. AI도 예외가 아닙니다.  
> AI가 창작자들에게 이렇게나 큰 스트레스를 준다면 누군가는 그 스트레스를 줄여야 하고, 완전히 상관없는 누군가가 아니라 응당 그 책임도 AI가 지고 줄여줘야 한다는 생각으로 만들고 있습니다.  
> 저는 기술과 AI가 창작자를 돕는 용도로 쓰일 수 있도록 제가 할 수 있는 것을 해나가겠습니다.  
> — **Behelit (베헤리트)** · [제작자 글 (note)](https://note.com/haiouno_tamago/n/n646c2484ec9d)

### 주요 특징
- **AI 0% · 완전 로컬 실행**: 생성형 AI 및 외부 학습 모델 미사용, 원고 외부 전송 없음.
- **‘배경(바깥) 선택 → 반전’ 정석 밑색 구조**: 클립스튜디오(CSP)에서 밑색을 까는 정석 방식 그대로, 선 밑 흰 틈 없이 깔끔한 밑색판(`BASE MASK`)을 생성합니다.
- **원본 선화 100% 보존**: 틈 닫기 보완선과 `댐 선(L)`은 계산에만 쓰이며 `LINE ART`에 그려지지 않습니다.
- **CSP 워크플로우 지원**: `.clip` / `.png` / `.psd` 드래그&드롭 지원, 클리핑이 걸린 4레이어 PSD(`LINE ART / PARTS / BASE MASK / PAPER`) 및 투명 PNG 내보내기.
- **일·한·영 3개국어 지원**: OS 언어 자동 감지 + 우측 상단 원클릭 전환.

### 사용법 (3단계)
1. [Releases](https://github.com/Behelitcavin/flat-assist/releases/latest)에서 **`FlatAssist.exe`** 다운로드 후 실행 (설치 불필요)
2. 선화 파일(`.clip` / `.png` / `.psd` 등)을 창에 드래그 & 드롭
3. 팔·다리 사이 닫힌 빈 공간은 **배경 클릭(`G`)**, 크게 열린 틈은 **댐 선(`L`)**으로 정리한 뒤 **PSD / PNG 저장**

---

## 🇺🇸 English

### Philosophy (On Technology, AI, and Creators)

**While AI coding assistants (Gemini, Codex, Claude Code) helped build this software, Flat Assist itself contains 0% AI models, 0% generative AI, and 0% external training weights.**  
All line extraction, gap closing, and base-mask generation run strictly on classical computer vision and geometry (OpenCV / SciPy / NumPy), 100% offline on your own PC. Your artwork is never uploaded and your original line art is never altered.

> Technological progress should not torment creators—it should be used to make creating easier and more comfortable, and AI is no exception.  
> If AI causes this much stress to creators, someone must work to reduce that stress—not an unrelated bystander, but AI itself taking responsibility to lighten the burden. I will continue doing what I can so that technology and AI are used to support creators.  
> — **Behelit** · [Creator's Essay (note, JP)](https://note.com/haiouno_tamago/n/n646c2484ec9d)

### Key Features
- **Zero AI Inside · 100% Local**: Pure classical CV & geometry. Completely offline.
- **Outside-Selection → Invert Masking**: Mirrors the standard Clip Studio Paint flatting workflow so fills sit cleanly under lines with zero white halos.
- **Original Line Art Untouched**: Gap-closing guides and manual dam lines (`L`) are used only for mask calculation.
- **CSP-Ready Export**: Drag & drop `.clip`, `.png`, or `.psd` and export 4-layer PSD (`LINE ART / PARTS / BASE MASK / PAPER`, clipped) or transparent PNGs.
- **Japanese / Korean / English UI**: Auto-detects OS language with instant switching.

---

<div align="center">

*Made by **Behelit · Gemini · Codex · Claude Code***

</div>
