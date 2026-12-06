# AsmLearn

アセンブラ言語を学び、書き、EXEにするまでを1つにまとめたポータブルツールです。
A portable tool to learn, write, and build assembly programs. (日本語 / English)

## 特徴 / Features

- 左にコードエディタ、右に解説の2画面構成
- 学習モード: NASM 20レッスン、HLASM 18レッスン。コード例をエディタに読み込める
- 開発モード: 命令リファレンス（検索・カテゴリ絞り込み）。カーソル位置の命令を右に自動表示
- Windows (NASM x64): アセンブル、リンク、実行までアプリ内で完結
- IBM z/OS (HLASM): 学習とコーディングのみ（コンパイルは非対応）。書き間違いを探す簡易の構文チェック付き
- 命令リファレンス: NASM 95件、HLASM 68件。「コードに挿入」で入力例を書き込み、Tabキーで次の入力位置へ移動
- 日本語 / English 切替
- インストール不要（フォルダを置くだけ）

## 使い方

1. 配布フォルダを任意の場所に置く
2. `AsmLearn-portable.exe` を起動
3. 上部メニューで「学習モード / 開発モード」「Windows (NASM) / IBM z/OS (HLASM)」を選ぶ
4. NASMモードでコードを書き、「コンパイル」→「実行」
5. 初回だけ「リンカ(GoLink)をダウンロードしますか？」と表示されるので「OK」を押す
   （インターネット接続が必要です。保存先は `AsmLearn-portable.exe` と同じ場所の `tools\golink`）

### GoLinkを手動で入れる場合

ダウンロードに失敗する場合や、オフラインで使う場合は手動で入れられます。

1. https://www.godevtool.com/Golink.zip をダウンロードして解凍
2. `GoLink.exe` を、`AsmLearn-portable.exe` と同じ場所の `tools\golink\` フォルダに入れる
   （フォルダがなければ作る）
3. アプリで「コンパイル」を押す

生成したEXEは、アプリと同じ場所の `output` フォルダに保存されます。

## 注意事項

- 自作のEXEは署名がないため、ウイルス対策ソフトが誤検知することがあります。
  `output` フォルダと `C:\asmlearn-tmp` を除外設定に追加してください。
- 一時ファイルは `C:\asmlearn-tmp` に作られます（ユーザー名に日本語が含まれる環境でNASMが失敗するため）。
- HLASMモードにはコンパイル機能がありません。

## 免責事項

- 本ソフトウェアは「現状のまま」提供されます。動作、正確性、特定の目的への適合性について、作者は一切保証しません。
- 本ソフトウェアの使用、または使用できなかったことによって生じたいかなる損害（データの消失、PCの不具合、業務の中断などを含む）についても、作者は責任を負いません。
- 本ソフトウェアで作成・実行したプログラムは、利用者自身の責任で扱ってください。アセンブラのプログラムは、OSやメモリを直接操作するため、誤りがあるとアプリの異常終了やファイルの破損を招くことがあります。他人から受け取った、内容のわからないコードは実行しないでください。
- 解説、コード例、命令リファレンスは学習用に作成したもので、内容の正確さや最新性は保証しません。正式な仕様は、Intel、AMD、IBM、Microsoft などの公式資料で確認してください。
- HLASMの構文チェックは、よくある書き間違いを探す簡易的なものです。チェックを通ったコードが、実際の z/OS で正しくアセンブル・実行できることは保証しません。
- GoLink は第三者（Jeremy Gordon 氏）のソフトウェアで、本ソフトウェアには含まれていません。GoLink の利用は、同氏の配布条件に従ってください。
- ウイルス対策ソフトの除外設定は、利用者自身の判断で行ってください。除外設定によって生じた問題について、作者は責任を負いません。
- 本ソフトウェアの仕様や配布は、予告なく変更・終了することがあります。

### Disclaimer

- This software is provided "as is", without warranty of any kind, including fitness for a particular purpose.
- The author is not liable for any damage arising from the use of, or inability to use, this software (including data loss, computer malfunction or business interruption).
- Programs you build or run with this software are your own responsibility. Assembly code works directly with the OS and memory, so mistakes can crash programs or damage files. Do not run code from unknown sources.
- The explanations, code samples and instruction reference are learning materials and are not guaranteed to be accurate or current. Check the official documentation from Intel, AMD, IBM, Microsoft and others for authoritative specifications.
- The HLASM syntax check is a simple helper for common mistakes. Passing it does not mean the code will assemble or run correctly on a real z/OS system.
- GoLink is third-party software by Jeremy Gordon and is not included. Its use is subject to its author's terms.
- Adding antivirus exclusions is your own decision. The author is not responsible for problems caused by them.
- This software and its distribution may change or end without notice.

## 商標について

IBM、z/OS は International Business Machines Corporation の商標です。
Windows は Microsoft Corporation の商標です。
AsmLearn はこれらの企業とは無関係の個人制作ツールです。

## 開発者向け

必要なもの: Node.js (LTS)

```cmd
npm install
npm run dev
```

ビルド:

```cmd
npm run build:dir        # フォルダ形式 (release\win-unpacked)
npm run build:portable   # 単一EXE形式
```

`tools\nasm\nasm.exe` を配置してからビルドしてください。
GoLink は配布物に含まれません（開発中は `tools\golink\GoLink.exe` があればそれを使います）。

## ライセンス

- AsmLearn 本体: MIT
- NASM: BSD 2-Clause
- GoLink: Copyright (c) Jeremy Gordon [MrDuck Software]. AsmLearn には**同梱していません**。
  初回のコンパイル時に、作者の公式サイト(https://www.godevtool.com/Golink.zip)から取得します。
  作者が公開しているチェックサムと一致した場合だけ保存します。
  詳細: https://www.godevtool.com/GolinkHelp/GoLink.htm （Legal stuff）
- 同梱ソフトの著作権表示とライセンスは、配布ZIPの `THIRD-PARTY-NOTICES.md` と `LICENSES` フォルダを参照。
