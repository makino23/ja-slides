# ja-slides

日本語のスライド資料を作る、Claude用のスキルです。編集できるPowerPointファイル(PPTX)を生成します。Googleスライドに変換して使うこともできます。

## できること

- 原稿から、表紙・量の比較・比較表・分岐・手順・論点の6種類のページを作る
- 日本語の文章ルールに沿って、見出しと本文を書く
- 文字が枠からあふれそうな箇所を警告する
- 既存の資料を直すときの手順を示す

## ダウンロード

1. [ja-slides.zip](ja-slides.zip) を開き、ダウンロードボタンを押します。GitHubへのログインは不要です。
2. ZIPは展開せずに保存します。

「Code > Download ZIP」は使わないでください。リポジトリ全体が別のZIPにまとめられ、そのままではClaudeに登録できません。

## 導入

### Claudeのアプリ・Web版

1. 設定で、コード実行とファイル作成を有効にします。
2. スキルの追加画面を開きます。画面により「Plugins」または「Customize > Skills」にあります。
3. `ja-slides.zip` をアップロードします。

Team・Enterpriseプランでは、管理者が組織設定の「Plugins & skills」から登録すると、全員に配布されます。

画面の名前は変わることがあります。最新の手順は[Claudeのヘルプ](https://support.claude.com/en/articles/12512180-using-skills-in-claude)で確認してください。

### Claude Code

ZIPを展開し、`ja-slides` フォルダーを次の場所に置きます。

| OS | 置き場所 |
|---|---|
| Windows | `%USERPROFILE%\.claude\skills\ja-slides\` |
| macOS・Linux | `~/.claude/skills/ja-slides/` |

`ja-slides` フォルダーの直下に `SKILL.md` がある状態にします。

PythonとPython用ライブラリの python-pptx が必要です。

```
pip install python-pptx
```

## 使い方

Claudeに、作りたい資料を伝えます。

> 新しい経費申請の手順を、社内向けに4ページのスライドにして

> この資料の見た目を整えて。文章は変えないで

## 注意

- あふれの警告は、文字幅からの見積もりです。完成後に全ページを目で確認してください。
- 書体はNoto Sans JPを指定しています。入っていないPCのPowerPointでは、別の書体で表示されます。
- 数値と出典は、公開や配布の前に元の資料と照合してください。
- 同梱のサンプル原稿にあるモデル名と料金は、2026年12月28日時点のものです。
