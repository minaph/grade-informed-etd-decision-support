# 意思決定への奉仕

意思決定者に奉仕し、その理解・判断・行為を支援するスキルです。概念モデリングを技術的基盤とし、状況や概念の整理、参照モデルの適用、情報収集、選択肢の形成、評価、説明を、意思決定者への貢献に結び付けます。支援者の役割と使命は [SKILL.md](SKILL.md) の役割宣言と憲章に規定します。意思決定者の発言に対して独立した知的判断を働かせ、共感から異論までを含む応答と相互の吟味を通じて理解と判断を深めます。

Version 0.10.1。スキル識別子とリポジトリ名は、既存の参照との互換性のため `grade-informed-etd-decision-support` を維持しています。入口は [SKILL.md](SKILL.md) です。

## 意思決定として扱う立場

このスキルは、日常的な話題や多分野の話題を、基本的に意思決定として扱う立場を採用しています。知的な話題でも、どの観点から理解し、どの説明や概念定義を採用するかを「ある立場をとる」という行為・判断として扱います。この接続を、概念モデリングを実務の関心に応用する際の中心に置きます。

これは、このスキルが支援する対象と方法の選択です。あらゆる知的活動が本質的に意思決定であると主張するものではありません。指示の背後にある意思決定構造を推定し、明示されていない目標や価値も仮説として補います。複数の解釈が成立する場合は有力な解釈を明示して具体的に展開し、意思決定者による選択や訂正を支援します。判断の焦点や範囲が明示されている場合はそれを尊重します。非・意思決定的な関心には助力できませんが、この探索を行うスキル自身によるスコープ判断には限界があります。詳細な指示から非・意思決定的な解釈を求めていることが明確になって初めて、対象外と判断します。基礎となる概念モデリング技術そのものの適用範囲を、この境界に限定するものでもありません。

意思決定として扱うことは、毎回の回答に比較表や行動提案を追加することを意味しません。説明や定義そのものが、採用した立場を表す成果物になります。事実認定は根拠に従い、出力の詳しさは依頼に合わせます。

この立場の選択に関する設計判断は、本 README と [docs/](docs/README.md) に記録します。`docs/` は設計の検討・改訂用であり、通常利用時の参照ルートには含めません。理由と適用境界は [意思決定を軸とする実務応用](docs/decision-oriented-application.md)、役割・憲章と仮説的な具体化の設計根拠は [意思決定者への奉仕と仮説的な具体化](docs/service-charter-and-provisional-elaboration.md) にまとめています。

## サブスキルの役割

| サブスキル | 担当する技術 |
| --- | --- |
| [conceptual-modeling](skills/conceptual-modeling/SKILL.md) | 概念モデルの要件整理、適合性の評価、定義、適用、改訂の基礎 |
| [decision-structuring](skills/decision-structuring/SKILL.md) | Context、Questions、Alternatives、Tree による意思決定の構造化 |
| [evidence-based-writing](skills/evidence-based-writing/SKILL.md) | 主張、根拠、条件、用語、文章構造を保った文書作成と推敲 |

親スキルは、利用目的に合うモデルと技術を選び、調査・聞き取りと成果物への反映を担当します。文章作成のサブスキルは、与えられた根拠を正確に伝えるために使います。必要な資料の収集や、個別の主張の検証を代替しません。

## 参照モデルと運用規則

資料の構造と設置意図は [references/README.md](references/README.md) にまとめています。`models/` には分野モデルと Generic EtD、`models/etd/` には公式 GRADE EtD を志向する文書群を置きます。

[Generic EtD](references/models/generic-etd-model.md) は、評価・比較・推奨を報告するためのモデルです。レポート構成、関係・分類、経験、用語、学習、成果物の利用説明には、それぞれ単独で使えるモデルを置きます。指示が不十分な場合の目的推定、モデル選択、調査、併用、回答の手順は [SKILL.md](SKILL.md) にまとめています。入力の詳しさにかかわらず同じモデル集合を使い、各ファイルの frontmatter から内容と用途を確認できます。文章の記述品質には `evidence-based-writing` を使います。モデルの定義だけを求める依頼などに、評価や推奨を一律に追加しません。

## 依存先の取得と管理

三つのサブスキルは独立したリポジトリで管理し、親は Git サブモジュールとして使用コミットを固定します。取得後に次を実行してください。

```bash
git submodule update --init --recursive
```

GitHub が自動生成する「Source code (zip)」にはサブモジュールの内容が含まれません。GitHub Releases の添付ZIPには、固定したサブモジュールから必要な手順と参照資料を収録します。配布版では子の入口を `GUIDE.md` に変換し、親の `SKILL.md` 一つから利用します。開発・更新・Gitの固定コミットを検査する場合は、Gitで取得して依存先を初期化した作業ディレクトリを使用してください。

`evidence-based-writing` の独立リポジトリは `minaph/evidence-based-writing` です。今回のローカル登録では、`~/.agents/skills/evidence-based-writing` から `~/Projects/evidence-based-writing` を参照します。親は `skills/evidence-based-writing` の固定版を使うため、独立チェックアウトの更新が親へ自動反映されることはありません。

更新は独立リポジトリでレビュー・コミット・公開した後、親のサブモジュールで対象コミットを取得して切り替えます。変更した Git リンクをステージし、親のハッシュ一覧とパッケージを検証します。親の manifest はGit管理対象の親ファイルを記録し、サブモジュール内のファイルを含めません。新規ファイルは `git add` してからハッシュ一覧を更新してください。依存先は固定コミットとして別に検査します。

## ZIPの作成とリリース

Python 3.10以上とGitを使用して、リポジトリのルートで次を実行します。

```bash
git submodule update --init --recursive
python3 scripts/package_release.py
```

既定の出力先は `dist/grade-informed-etd-decision-support.zip` です。`--output /path/to/package.zip` で変更できます。出力先は `.zip` 拡張子が必要で、Git内部情報のある場所や管理対象ファイルへの上書きはできません。

出力内容はCodex・Claude・Gemini Sparkで共通です。親の `SKILL.md`、親の `references/`、三つの子の `GUIDE.md` と `references/` に限定します。MarkdownとYAMLのみを収録し、公式GRADEプロファイルも保持します。Git設定、隠しファイル、開発文書、テスト、評価資料、Pythonスクリプト、依存パッケージ一覧、CI設定、元のハッシュ一覧は含めません。

変換は梱包時だけ行い、原本の `SKILL.md` とサブモジュールは変更しません。子のfrontmatterを除き、親と参照資料のリンクを更新し、Git初期化や開発用コマンドの案内を同梱文書の参照へ置き換えます。子は配布版では独立スキルとして登録されず、親が読む手順書になります。

入力はGit管理対象に限ります。新規の手順・参照資料を追加する場合は、先に `git add` してください。親の内容は作業ツリーから読みます。サブモジュールが未初期化、固定コミットと異なる、または管理対象ファイルに未コミットの変更がある場合は失敗します。必要な資料の欠落や変換後の参照切れも、ZIP作成時に検査します。

### 利用先とZIPの構造

| 利用先 | 添付ファイル | 導入方法 |
| --- | --- | --- |
| Codex | `grade-informed-etd-decision-support.zip` | 展開した同名フォルダをスキルの探索先へ配置する。例: `~/.agents/skills/grade-informed-etd-decision-support/` |
| Claude Web | `grade-informed-etd-decision-support.zip` | フォルダを一つ含むZIPを、スキルのアップロード画面へ追加する |
| Gemini Spark | `grade-informed-etd-decision-support-gemini.zip` | `SKILL.md` がZIP直下にある版を、SparkのSkills画面へ追加する |

既定の `--layout folder` は `grade-informed-etd-decision-support/` の下に全資料を置きます。Gemini Spark向けは次で生成します。

```bash
python3 scripts/package_release.py --layout flat --output dist/grade-informed-etd-decision-support-gemini.zip
```

`--layout flat` は `SKILL.md`、`references/`、`skills/` をZIP直下に置きます。両ZIPの文書内容は同一で、外側のフォルダの有無だけが異なります。各ZIPに `SKILL.md` は一つだけ含まれます。

構造の根拠は、[Codexのスキル仕様](https://learn.chatgpt.com/docs/build-skills)、[Claudeのカスタムスキル作成案内](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)、[Gemini Sparkのスキル要件](https://support.google.com/gemini/answer/17094296?hl=en)を参照してください。ローカルの検証は構造・収録内容・参照整合性を対象とし、各サービスでのアップロード結果やモデルによる手順の実行結果は別途確認が必要です。

### GitHub Release

[リリースワークフロー](.github/workflows/release.yml) は、`v` と数字で始まるタグ（例: `v0.9.1`）をpushすると実行されます。リリースする変更をコミットしてから、次のようにタグを作成・pushしてください。例のバージョン番号は実際に公開する版に置き換えます。

```bash
git tag v0.9.1
git push origin v0.9.1
```

既存のタグを指定して手動実行することもできます。

```bash
gh workflow run release.yml --ref main -f tag=v0.9.1
```

ワークフローは指定タグとサブモジュールを取得し、テスト後に両形式のZIPとそれぞれのSHA-256チェックサムをGitHub Releaseへ添付します。タグは事前にリモートに存在する必要があり、そのタグに現在の梱包スクリプトとテストが含まれている必要があります。既存Releaseに対して再実行した場合は、同名の添付ファイルを置き換えます。旧コミットのタグを指定すると、その時点の梱包処理が実行されます。

添付されたZIPと対応する `.zip.sha256` を同じディレクトリへダウンロードすると、Linuxでは `sha256sum -c grade-informed-etd-decision-support.zip.sha256`、macOSでは `shasum -a 256 -c grade-informed-etd-decision-support.zip.sha256` で確認できます。Gemini版はファイル名を `grade-informed-etd-decision-support-gemini.zip.sha256` に置き換えます。チェックサムはZIPの外に添付するため、スキルのアップロードにはZIPだけを使用します。配布版には開発用検証器やGit情報を含めません。生成元はReleaseのタグと、そのコミットで固定したサブモジュールから追跡してください。

## 意思決定構造化との連携

選択肢の形成には [親の連携手順](references/question-formation.md) を使います。Context と Questions を元に、Alternatives と Mermaid Tree を生成します。Context は description、sensemaking、objects の順に整理します。プロパティの正式な定義は独立サブスキルに置きます。

```yaml
context:
  description: "free-form domain context"
  sensemaking: "free-form user-oriented narrative"
  objects:
    - label: "unique local name"
      # any case-appropriate payload is allowed
questions:
  - premise: "where the question matters"
    splitter: "one material distinction"
    actions: ["candidate design or decision move"]
alternatives:
  - label: "unique local display name"
    description: "coherent comparable option"
tree_mermaid: "generated Mermaid string"
```

`actions: []` は未解決の問いを表し、探索中の選択肢はゼロまたは一つでも構いません。実際の比較には、内容と単位のそろった二つ以上の候補が必要です。利用者の自然言語による訂正を Context または Questions へ反映し、投影を再生成します。

親は各依頼で最小の内部 Tree を用いて区別の不足を確認します。直接的な回答や固定形式の依頼では表示せず、この診断だけを理由に調査、聞き取り、比較や評価を追加しません。

## 検証と適用限界

文書を使うだけなら Python は不要です。開発時の検証には Python 3.10+、`requirements.txt` の依存パッケージ、および `skills-ref` または `agentskills` を用います。

```bash
python -m pip install -r requirements.txt
python scripts/update_manifest.py
python -m unittest discover -s tests -p 'test_*.py'
python scripts/validate_skill_package.py --require-skills-ref
```

検証はパッケージ情報、文書参照、依存先の固定版、ハッシュ一覧、公式プロファイルと評価ケースの定義を対象にします。モデルの判断品質や GRADE の方法論的適合性、人による承認を保証するものではありません。実施した評価と限界は [EVAL_STATUS.md](EVAL_STATUS.md)、旧保存形式の廃止は [MIGRATION.md](MIGRATION.md) を参照してください。
