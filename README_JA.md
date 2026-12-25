# ARS-Codex

[![Version](https://img.shields.io/badge/version-v3.24.7-blue)](VERSION)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey)](https://creativecommons.org/licenses/by-nc/4.0/)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20784820-blue)](https://doi.org/10.5281/zenodo.20784820)
[![Sponsor](https://img.shields.io/badge/sponsor-Buy%20Me%20a%20Coffee-orange?logo=buy-me-a-coffee)](https://buymeacoffee.com/crucify020v)

ARS-Codex は、[Academic Research Skills（ARS）Claude Code 版](https://github.com/Imbad0202/academic-research-skills) の Codex ネイティブな sibling ディストリビューションです。独自の plugin ID、パッケージング、および runtime adapter を持ち、リリース番号は `3.22.0` から内包する ARS に揃えます。

このリポジトリは、ARS ワークフローの内容を単一の Codex スキルとして同梱（ベンダリング）しています。

```text
skills/academic-research-suite/
  SKILL.md
  manifest.json
  agents/openai.yaml
  ars/
    deep-research/
    academic-paper/
    academic-paper-reviewer/
    academic-pipeline/
    sr-screener/
    experiment-agent/
    commands/
    hooks/
    docs/
    tests/
    shared/
```

元の Claude Code ARS チェックアウトは変更されません。アップストリームの内容は検証済みのリリースコミットからコピーされ、`skills/academic-research-suite/SKILL.md` の Codex ルータを通じて適合されます。

## Claude Code ARS との関係

このリポジトリは ARS-Codex です。元の Claude Code ARS ディストリビューションを利用する場合は、[Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) をご使用ください。

Claude Code ネイティブのスキルレイアウト、Claude 固有の agent-team 動作、または元の ARS 開発履歴が必要な場合は Claude Code リポジトリを、Codex ネイティブの単一スイートスキルが必要な場合はこのリポジトリを使用してください。

## バージョニング

この ARS-Codex パッケージのバージョンは `3.24.7` です。リポジトリルートの `VERSION` ファイル、`skills/academic-research-suite/SKILL.md` のメタデータバージョン、および `skills/academic-research-suite/manifest.json` の `adapter_version` は、完全なパッケージバージョンを示します。`3.22.0` 以降、基本バージョンは上流に合わせ、Codex 固有の修正版には `+codex.N` を付けます。過去の `0.1.x` 番号は履歴として保持します。上流のバージョン、tag、完全な commit は `manifest.source_repositories[]` に記録します。

パッケージレベルの変更内容は [`CHANGELOG.md`](CHANGELOG.md) にまとめられています。

ベンダリングした ARS は **v3.24.7**、`Imbad0202/academic-research-skills@8fe2f06ed7059b66aa07f40e0ecbfdfb4189dfbb`。

**Python スクリプトを使う場合は、PyYAML をご自身で更新してください。**
ARS-Codex の実行環境で Python 3.10 以上を使い、
`python3 -m pip install --upgrade "PyYAML>=6.0.5"` を実行します。
ARS-Codex を更新しても PyYAML は更新されず、スクリプトはインストール済みのバージョンを確認しません。
この更新は細工された YAML による過剰な CPU 消費を防ぎます（CVE-2026-142207）。

Codex のルーターは、自分の原稿の一部を直すよう明示的に依頼された場合に改訂モードを選びます。
オプションの Python プランナーは従来の判定規則を使います。プランナーで部分的な修正を依頼する場合は、
`ars-revision` の後に半角スペースを 1 つ入れてから、修正内容を入力してください。

```text
ars-revision 自分の論文の方法の段落を修正してください。
```

引用はスタイル別に照合し、
確認できた出典の誤りと書式の誤りを分けて報告します。Zotero は Better BibTeX JSON に対応し、
Obsidian はフロントマターが不正なノートを却下リストに記録します。文献選定では Covidence CSV
の年を読み取れます。再取り込みで引用キーが変わる場合があるため、既存の原稿をご確認ください。

上流の #1250 は Claude Code で同じ IEEE の例を 3 回試しただけです。
実際の Codex セッションでの改訂モードの選択と引用検証、書誌サービスへの実接続、
Windows ネイティブ環境での動作は未検証です。
単一の入口、6 つのワークフロー、言語ペア `zh-tw-en` を維持し、Claude hooks は無効のままです。

## モデルと実行方式

この checkout の [project 設定](.codex/config.toml) は、プロジェクトを信頼した新しい Codex session で `gpt-6.3-astra` と `xhigh` reasoning を選びます。skill のインストールではこの設定はコピーされず、実行中の session のモデルも変更できません。Planner は通常の作業に `medium`、複雑な作業に `xhigh` を提案します。これは初期方針であり、最適と実測された設定ではありません。`ultra` は Codex で明示的に選ぶ難しい作業向けで、contained citation transport は拒否します。

標準はネイティブの適応的な実行です。独立した作業を必要に応じて範囲の明確な subagent に渡し、lead agent も他の作業を続けます。固定 full-runtime topology と hooks は引き続き opt-in です。[モデル実行方針](skills/academic-research-suite/codex/model-runtime-policy.md)と[システムカード対応監査](skills/academic-research-suite/codex/audits/2026-09-06-model-alignment.md)を参照してください。

## ARS-Codex Plugin のインストール

Codex CLI で GitHub marketplace を追加し、ARS-Codex をインストールします。

```bash
codex plugin marketplace add Imbad0202/academic-research-skills-codex --ref main
codex plugin add ars-codex@ars-codex
```

後で plugin を更新する場合：

```bash
codex plugin marketplace upgrade ars-codex
codex plugin add ars-codex@ars-codex
```

**Windows の更新障害：** 更新失敗後に `marketplace-upgrade-*` ディレクトリが
増え続けたり、システムドライブがいっぱいになったりする場合は、再試行を止めて
[ローカル marketplace の復旧手順（英語）](docs/windows-marketplace-recovery.md)
を開いてください。ドライブがいっぱいの場合は、まず手順 1 に従って Codex を終了し、
安全に空き容量を確保します。Codex CLI 0.164.0 には残った一時ディレクトリを削除する
上流の修正が含まれているため、次に Codex Desktop に同梱された CLI のバージョンを確認し、
古ければ更新してください。0.164.0 以降でも残ったディレクトリが増え続ける場合は、
手順の続きに従ってください。使用中のコピーの保存、ARS のソースのみをローカルに切り替える方法、
確認と手動更新を説明しています。切り替え後は `marketplace upgrade` ではなく、その手順で
手動更新してください。plugin を無効にするだけでは不十分です。設定済みの plugin が無効でも
Codex がファイルを更新する場合があります。
この手順は [#43](https://github.com/Imbad0202/academic-research-skills-codex/issues/43) の回避策です。
そこで報告された Windows の `os error 5` は、0.164.0 ではまだ再テストされていません。

Codex Desktop では、**Plugins** からこのリポジトリを追加し、
**ARS-Codex** をインストールすることもできます。

```text
Marketplace source: https://github.com/Imbad0202/academic-research-skills-codex.git
Branch/ref: main
Plugin: ars-codex
```

Plugin ルートは `plugins/ars-codex/` です。`skills/` にはシンボリックリンクではなく
`academic-research-suite` の実体コピーが含まれるため、Windows の Codex Desktop
plugin キャッシュでも bundled skill を正しく登録できます。

インストール後は新しい Codex セッションを開き、`$ars-codex:academic-research-suite` を呼び出すか、
同梱 workflow に該当する学術研究タスクを直接記述してください。

## Skill の直接インストールと更新

Plugin を使わず、このリポジトリパスからスキルを直接インストールすることもできます。公開および認証付き GitHub アクセスの両方で一貫して動作するよう、`--method git` を使用します。

```bash
python "$HOME/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo Imbad0202/academic-research-skills-codex \
  --ref main \
  --path skills/academic-research-suite \
  --method git
```

既存のインストールを更新する場合:

```bash
rm -rf "$HOME/.codex/skills/academic-research-suite"
python "$HOME/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo Imbad0202/academic-research-skills-codex \
  --ref main \
  --path skills/academic-research-suite \
  --method git
```

インストール後に新しい Codex セッションを開いてください。既存の Codex セッションは古いスキルキャッシュを保持している場合がありますが、他の Claude や Codex のセッションを閉じる必要はありません。

`/skills` で確認してください。ARS-Codex エントリが1つ（`academic-research-suite` または `ARS-Codex`）表示されるはずです。このパッケージから `academic-paper`、`academic-pipeline`、`deep-research`、`academic-paper-reviewer` が個別のスキルとして表示されては**いけません**。表示される場合は、上記の更新コマンドで再インストールし、新しい Codex セッションを開いてください。

## Codex ドキュメント

- [Codex セットアップ](skills/academic-research-suite/ars/docs/SETUP.md) - インストール、`ars-*` エイリアス、オプションツール、Material Passport アダプター、および未対応の Claude プラグイン機能について説明しています。
- [Codex アーキテクチャ](skills/academic-research-suite/ars/docs/ARCHITECTURE.md) - Codex ランタイムオーバーレイを含む ARS パイプラインの論理構成を説明しています。

## 使い方

プラグインとしてインストールした場合は `$ars-codex:academic-research-suite`、スキルを直接インストールした場合は `$academic-research-suite`（単数形）で明示的に呼び出します。以下の例ではプラグインの名前を使います。名前の後には半角スペースを入れてください。コロンを続けると Codex は名前を認識しません。呼び出すときは、研究タスクの説明とともにソースファイル、メモ、草稿テキスト、レビュアーコメント、または出力の制約条件を提供してください。

```text
Use $ars-codex:academic-research-suite to help me plan a systematic literature review on
AI adoption in higher education quality assurance.
```

Codex アダプターはリクエストを以下の6つの ARS ワークフローのいずれかにルーティングします。

| ワークフロー | 用途 | プロンプト例 |
|---|---|---|
| `deep-research` | 研究質問の精緻化、文献レビュー、システマティックレビュー、メタ分析、ファクトチェック | `Use $ars-codex:academic-research-suite to build a systematic review protocol for AI in higher education QA.` |
| `academic-paper` | 論文のアウトライン、執筆、アブストラクト、リビジョン、引用フォーマット、AI 開示 | `Use $ars-codex:academic-research-suite to turn these notes into an IMRaD paper outline and drafting plan.` |
| `academic-paper-reviewer` | 原稿レビュー、模擬ピアレビュー、編集判断、再レビュー | `Use $ars-codex:academic-research-suite to review this manuscript and produce a journal-style decision letter.` |
| `academic-pipeline` | 整合性ゲート、レビュー、リビジョン、最終チェックを含むエンドツーエンドの研究→論文ワークフロー | `Use $ars-codex:academic-research-suite to run an end-to-end research-to-paper pipeline from topic to revised manuscript.` |
| `sr-screener` | 明示的に要求した適格性ルール、タイトル／要旨・全文スクリーニング、裁定、監査、報告 | `Use $ars-codex:academic-research-suite sr-screener ta-screen these records against my confirmed protocol.` |
| `experiment-agent` | コード実験の計画、ヒューマンスタディプロトコル、統計的解釈、再現性検証 | `Use $ars-codex:academic-research-suite to plan a code experiment and define reproducibility checks.` |

`sr-screener` の8モードは `protocol`、`quick`、`pilot`、`ta-screen`、`ft-screen`、`adjudicate`、`audit`、`report` です。スクリーニングは明示的な要求でのみ起動し、`deep-research` の `systematic-review` から自動移行しません。研究チームが適格性ルールを確認し、AI の判断を検証します。全件のタイトル／要旨スクリーニングには、チームのラベルと比較してチームが次段階へ進めたレコードを一件も見逃さない pilot が必要です。ユーザーによる override は記録します。両 reviewer が除外したレコードの再現可能な標本（最低20件、既定100件、それより少なければ全件）を senior reviewer が QC するまで、件数は暫定です。欠落した判断や形式不正の判断は pending のままです。スクリプトは合成テストの対象ですが、スクリーニング精度は未測定です。

### Claude スタイルのエイリアス

Claude Code v3.7 では `/ars-*` スラッシュコマンドがインストールされます。Codex には同等のプラグインコマンドレジストリがないため、このパッケージは単一の `$ars-codex:academic-research-suite` スキル内でコマンドの目的をエミュレートします。どちらの形式でも使用可能です。

```text
Use $ars-codex:academic-research-suite ars-plan my paper on AI governance in universities.
```

または、Codex クライアントがスラッシュ付きテキストを通常のユーザーメッセージとして渡す場合:

```text
/ars-plan my paper on AI governance in universities.
```

スラッシュ入力がクライアント側でインターセプトされる場合は、プレーンなエイリアス形式を使用してください:

```text
ars-plan my paper on AI governance in universities.
```

| Claude コマンド | Codex エイリアス | ルーティング先ワークフロー |
|---|---|---|
| `/ars-plan` | `ars-plan` | `academic-paper` `plan` モード |
| `/ars-outline` | `ars-outline` | `academic-paper` `outline-only` モード |
| `/ars-abstract` | `ars-abstract` | `academic-paper` `abstract-only` モード |
| `/ars-lit-review` | `ars-lit-review` | `academic-paper` `lit-review` モード |
| `/ars-citation-check` | `ars-citation-check` | `academic-paper` `citation-check` モード |
| `/ars-disclosure` | `ars-disclosure` | `academic-paper` `disclosure` モード |
| `/ars-format-convert` | `ars-format-convert` | `academic-paper` `format-convert` モード |
| `/ars-revision-coach` | `ars-revision-coach` | `academic-paper` `revision-coach` モード |
| `/ars-revision` | `ars-revision` | `academic-paper` `revision` モード |
| `/ars-full` | `ars-full` | `academic-pipeline` フルワークフロー |

### 作業パターン

最良の結果を得るには、ワークフローの目標と現在の資料の状況を伝えてください:

```text
Use $ars-codex:academic-research-suite.

Goal: write a journal article.
Current materials: I have a literature matrix and rough findings, but no outline.
Output needed now: paper architecture and missing-evidence checklist.
Constraints: English, APA 7, higher education policy audience.
```

論文のトピックや大まかな研究方向しかなく、明確な研究質問がまだない場合は、Codex ルータが ARS のソクラテス式スコーピングから開始するようにしてください:

```text
Use $ars-codex:academic-research-suite.

I want to write a paper on AI adoption in higher education quality assurance.
I do not yet have a clear research question.
Please use SCR / Socratic dialogue to help me narrow the question first; do not write an outline yet.
```

想定ルート: まず `deep-research` の `socratic` モードにルーティングされます。ARS は絞り込みのための質問を行い、研究質問が収束するまでアウトラインや草稿の作成は行いません。

レビュータスクの場合、原稿または原稿へのパスと、希望するレビューモードを指定してください:

```text
Use $ars-codex:academic-research-suite to review this paper.
Mode: full review.
Focus: methodology, contribution, citation integrity, and likely desk-reject risks.
Output: reviewer reports plus editorial decision letter.
```

段階的パイプラインの場合、Codex に全過程をサイレントに実行させるのではなく、チェックポイントを要求してください:

```text
Use $ars-codex:academic-research-suite to start an academic-pipeline run.
Begin with Stage 0 intake and stop after producing the pipeline dashboard.
```

### スモークテスト

新しい Codex セッションで以下を実行します:

```text
/skills
```

期待される結果: ARS エントリは1つのみ。

続いてソクラテスルーティングをテストします:

```text
Use $ars-codex:academic-research-suite.
I want to write a paper on AI adoption in higher education quality assurance.
I do not yet have a clear research question.
```

期待される結果: `deep-research` の `socratic` モードにルーティングされ、絞り込みの質問が行われます。

CLI スモークテスト:

```bash
codex exec --ephemeral --sandbox read-only \
  -C /path/to/academic-research-skills-codex \
  'Use $ars-codex:academic-research-suite. Router smoke test only. User request to classify: I want to write a paper on AI adoption in higher education quality assurance, but I do not yet have a clear research question. According to the academic-research-suite router, classify the workflow and mode.'
```

### 非ブロッキング Codex 警告

以下の Codex メッセージは、ARS のインストール失敗を意味するものではありません:

- `[features].codex_hooks is deprecated` - 便利なタイミングで Codex 設定を更新してください。ARS-Codex は通常の使用において hooks を必要としません。
- `hooks need review before they can run` - hooks を使用する場合は個別にレビューしてください。ARS-Codex はベンダリングされた Claude hooks をトレーサビリティメタデータとして扱い、それらを必要としません。

### Codex アダプターの動作

ARS は元々 Claude Code 向けに作成されました。この Codex パッケージでは以下の通りです:

- ベンダリングされた `agents/*.md` ファイルはロールおよびフェーズプロンプトとして使用されます。
- ベンダリングされた `commands/ars-*.md` ファイルはプロンプトレシピのみとして機能します。Codex はこれらをスラッシュコマンドとして登録しません。
- ベンダリングされた `hooks/hooks.json` ファイルはアップストリームのトレーサビリティのためのみ保持されています。Codex はこのパッケージから Claude Code hooks をインストールしません。
- Codex は現在のタスクと権限の範囲で独立した作業をネイティブ subagent に委譲でき、lead agent も他の有用な作業を続けます。
- Web/ソース検証には Codex のブラウジング機能を使用し、現在の事実や外部情報が関係する場合はソースを引用する必要があります。
- クロスモデル検証はデフォルトで無効です。この Codex パッケージで明示的に要求された場合は、`ars/shared/cross_model_verification.md` に従って provider を設定し、provider、model、送信される内容の種類を示したうえで、外部送信前にユーザーの明示的な同意を得てください。外部レビュアーは設定済み provider API を通じて呼び出され、現在の Codex model で代替実行されることはありません。
- アップストリームの「fresh Claude Code session」という記述は、このパッケージでは新しい Codex セッションを意味します。Material Passport のリセットセマンティクスは引き続き適用されます。
- 引用、ソース、統計、またはジャーナルポリシーが検証できない場合、Codex は根拠を捏生するのではなく、未検証としてマークする必要があります。

### ARS v3.24.7 パリティ

このパッケージは、Codex に同等の概念が存在する範囲で、アップストリーム ARS `v3.24.7`（`8fe2f06ed7059b66aa07f40e0ecbfdfb4189dfbb`）を適合し、モデルと runtime overlay を記録します。

スクリプトによる引用検証と査読者の提案文献の確認には、それぞれ利用者の明示的な依頼が必要です。
いずれも実行前に、DOI 全体を `doi.org` に送信する場合があることと、DataCite または JaLC が
登録した DOI は書誌情報の取得のためにその機関にも送信する場合があることを伝えます。
索引のキャッシュがあっても、この両方の照会が発生し得ます。引用検証では手動登録の文献を除外し、
提案文献の確認では検証用キャッシュを使わずに照会します。`ars-full` だけではどちらも起動しません。

| アップストリーム ARS 機能 | Codex パッケージの動作 |
|---|---|
| インストール可能な単一プラグイン | 単一の `academic-research-suite` skill を同梱するネイティブ Codex plugin `ars-codex` |
| `/ars-*` スラッシュコマンド | スキルルータ経由で `ars-*` エイリアスとしてエミュレート。ネイティブのスラッシュコマンドではありません |
| `skills/` シンボリックリンクから自動検出される5つのアップストリームスキル | 単一の Codex ルータスキルがワークフローを選択し、ベンダリングされたワークフロー `WORKFLOW.md` ファイルを読み込みます |
| プラグイン同梱の agent | ロール/フェーズプロンプトを、依存関係と runtime 権限に応じてインラインまたは範囲を限定したネイティブ subagent で実行します |
| 4つのコマンド（`ars-full`、`ars-reviewer`、`ars-revision-coach`、`ars-citation-check`）は `model:` を省略し、軽量モードは `model: sonnet` を保持 | これらのコマンドは現在の Codex セッションモデルを継承します。軽量モードの `sonnet` はアップストリーム Claude メタデータとして保持され、セッションモデルを上書きしません |
| 保護対象 agent の `tools:` allowlist | 最小権限のロール境界として保持され、委譲された owner に Bash やネットワーク transport は付与されません |
| Canonical cross-model handoff envelope | Dispatcher が envelope を検証し、同意後は payload のみを送信して、閉じた結果ルーティング contract に従います |
| 用途を限定した Codex citation transport | 明示的に設定・要求され、同意が得られた場合のみ、狭い citation-integrity チェックに使用されます |
| Run ledger と引き継ぎ確認 | passport ファイルがある場合、pipeline prompt はユーザーの原文、ステップの実行記録、ファイルハッシュをローカルに記録するよう呼び出し元に指示します。決定的なレポートが圧縮、再開、subagent の返却後の引き継ぎを確認しますが、新しい承認の根拠にはなりません |
| 決定的な略語チェック | 呼び出し元が保存済みの草稿と要旨をローカルで検査し、部分的な検査範囲を明示します。レビュー添付は助言に限定し、判定、改訂ロードマップ、再レビュー基準の根拠にしません |
| 実験ロック値の検証 | 項目は理由を添えて `repro_lock: null` を使える（以前のリリースは受け付けない）。必須のロック値はフィールド規則に従う必要があり、これまで通っていた passport の一部は失敗する |
| 査読設定カードの確認 | Phase 0 の後ですべてのカードを表示し、利用者が自分のターンで全体を承認するまで査読席を開始しない。利用者本人の依頼でのみ省略。遵守は未測定 |
| 編集判定書の添付 | 推奨文献チェックは明示的な依頼があった場合のみ実行します。レビュー指摘チェックは隔離されたツールなしの subagent が行い、呼び出し元で判定しません。どちらも判定、改訂ロードマップ、再レビュー基準の根拠にしません |
| 指示とデータの境界およびルーティング | Workflow intake、dispatch、ツールで読む第三者の文章をデータとして扱い、明示的な要求は入力不足でも選択したモードに留めます。Claude の起動 hooks は有効化しません |
| 中国語 APA 7 引用チェック | 著者省略の例外と参考文献の著者欄を保持し、画数順の逆転に証拠がある場合のみ並べ替えを提案します。目に見える構文エラーと未検証の出典主張を区別します |
| 証拠に結び付いた review／revision | 永続的な evidence row、確認済み criteria、非ランキング roadmap、author adjudication、revision-evidence bundle を保持します |
| Socratic の研究質問 authorship | 非収束だけでは system-authored candidate RQ を生成せず、non-generation モードからの退出にはユーザーの明示的な要求が必要です |
| カテゴリ型 reviewer judgement と panel provenance | Live package は `NOT_CALIBRATED` のままとし、数値 score、weight、aggregate、ranking、二値 independence claim を捏造しません |
| Review criteria と human-subjects authority | Venue／criteria と ethics／data-protection authority はユーザー確認を必須とし、Codex は承認を推測・模擬しません |
| 任意の PDF content classifier | sandbox 化された classifier は opt-in advisory であり、構造的 PDF preflight の結果を上書きできません |
| Cross-model Reviewer 2 と re-review judge | provider 設定と送信内容への同意がある場合のみ有効。固定席、Judge Record、単一モデル family／fallback の開示を保持します |
| キャッシュ stale advisory とライブ再検証 | ローカルキャッシュが既定。stale 行は advisory のみで、`ARS_CACHE_REVALIDATE=1` がライブ書誌再検証を有効にします |
| リスク層別 claim・scope・novelty チェック | 高影響 claim 優先サンプリングと、gate を阻害しない scope／search-bounded novelty advisory を保持します |
| ローカル PDF 読取整合性 preflight | 構造的な pypdf preflight と sidecar contract が既定です。parser 不在や修復警告は明示的な `UNAVAILABLE` advisory のまま保持され、上記 v3.20 classifier は opt-in のみです |
| 人間読了範囲 attestation | 新規 mark ごとにユーザー所有の `read_scope` を必須とし、scope のない legacy record は unknown のまま、部分カバレッジを全文読了として扱いません |
| Claim coverage と限定的な評価基盤 | 正確な registered-claim coverage、drift disposition、claim-standing tool、blind ideation assignment は provenance と未測定境界を保持し、semantic completeness や correctness を証明しません |
| 改訂 claim-drift ガード | v3.20 の非ランキング roadmap と author-adjudication contract を、claim-strength ladder、revision-evidence bundle、deterministic token-conservation checker、held-out 測定セットと組み合わせます |
| Panel／degradation／pipeline-boundary の実行可能チェック | hermetic テストとともにベンダリングされ、オプションの full-runtime manifest から公開されます |
| SessionStart および SubagentStop hooks（更新通知を含む） | トレーサビリティのためのみベンダリングされています。Codex は Claude hooks をインストールまたは実行しません |
| Plugin marketplace の更新 | `codex plugin marketplace upgrade ars-codex` の後に `ars-codex@ars-codex` を再追加します。Skill の直接インストールは引き続き再インストールまたは pull で更新します |
| Claude Code Agent Team | ネイティブ Codex subagent は作業に応じて適応的に使います。別の固定 topology は opt-in です |
| アップストリームドキュメントのクロスモデル provider ディスパッチ | デフォルトでは無効。provider 設定とユーザー同意が明示された場合のみ使用できます |

### オプション: 外部クロスモデルレビュアー API

レビュアーのキャリブレーションやクロスモデルの悪魔の代弁者（devil's advocate）チェックには、
`ars/shared/cross_model_verification.md` に記載された provider tuple のいずれかを設定してください。例:

```bash
export OPENAI_API_KEY="<your-openai-api-key>"
export ARS_CROSS_MODEL="gpt-6.3-astra"
```

`gpt-6.3-astra` は両方の検証 transport で provisional です。GPT session が GPT 検証者を使う場合は同じ family の別の実行であり、異なる family による検証ではありません。provider・送信内容・費用への同意は引き続き必要です。

その後、プロンプトでクロスモデル検証を明示的に要求してください。provider が設定されていない場合、または送信内容の種類に対する明示的な同意がない場合、ARS-Codex はシングルランタイムレビューにフォールバックし、クロスモデル検証が利用不可であったことを報告します。

## サポートとスポンサーシップ

ARS-Codex があなたの研究ワークフローに役立った場合、[Buy Me a Coffee](https://buymeacoffee.com/crucify020v) からメンテナンスをサポートいただけます。

## セキュリティ

脆弱性については公開 issue を開かないでください。非公開報告の手順は [`SECURITY.md`](SECURITY.md) に従い、最新のローカル検証サマリーは[リリース準備およびセキュリティレポート](security_best_practices_report.md)を参照してください。

### 高度な利用のためのファイルレイアウト

エントリポイントは以下の通りです:

```text
skills/academic-research-suite/SKILL.md
```

ワークフローの内容は以下に配置されています:

```text
skills/academic-research-suite/ars/<workflow>/
```

共有スキーマ、コンプライアンスルール、およびクロスワークフローのコントラクトは以下に配置されています:

```text
skills/academic-research-suite/ars/shared/
```

パッケージのデバッグや更新を行う際は、これらのパスを維持してください。多くの ARS ワークフローファイルが `shared/`、`scripts/`、`examples/`、および他のワークフローディレクトリを相互参照しています。

## 更新ポリシー

更新は、選択されたアップストリーム ARS コンテンツを `skills/academic-research-suite/ars/` に同期します。Claude Code リポジトリを無差別にミラーしないでください。`.claude/`、`.claude-plugin/`、ソースの `.gitignore`、および Codex で不要なシンボリックリンクのみのエイリアスディレクトリなど、Claude/プラグインローダーファイルは除外してください。ネストされたアップストリーム `.github/` workflow は、非アクティブな traceability と self-test fixture として保持できます。

### 非アクティブなアップストリームスクリプト

一部のアップストリームメンテナンススクリプトはベンダリングされていますが、`.claude/CLAUDE.md` のようなベンダリングされていない Claude Code 入力を必要とするため、この Codex パッケージでは意図的に非アクティブになっています。アップストリームスクリプトを Codex CI に組み込む前に、`skills/academic-research-suite/manifest.json` の `inactive_upstream_scripts` を確認してください。

## 貢献者と謝辞

**Cheng-I Wu** - ARS スイートおよびこの Codex ディストリビューションのメンテナー。

**Codex** - メンテナーの指示のもと、Codex アダプターのパッケージング、ルータポリシーの強化、テスト修正、およびリリース準備レビューを支援。

ベンダリングされたアップストリーム ARS の貢献者は、[`skills/academic-research-suite/ars/README.md`](skills/academic-research-suite/ars/README.md#contributors) に記載されています。
