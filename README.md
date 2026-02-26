# Skill Creator Skill

Kiroエージェント用の「Agent Skills」を対話的に自動生成するためのメタSkillです。

ユーザーから要件をヒアリングし、ベストプラクティスに準拠した `SKILL.md` および関連ファイル（`scripts/`, `references/`, `assets/`）のセットを自動で構築・配置・検証します。

## 概要

このSkillは、新しくKiro用のSkillを作成したい開発者やユーザーをサポートします。
適切なディレクトリ構成、YAML frontmatterの記述、Progressive Disclosure（段階的開示）の原則に則ったファイル分割など、手作業で行うと煩雑なルール準拠を自動化します。

## 主な機能

- **対話的な要件ヒアリング**: Skill名、目的、トリガー条件、配置スコープなどを対話形式で収集します。情報が不足している場合はWeb検索で補完を試みます。
- **自動バリデーションと変換**: 
  - Skill名の `kebab-case` 検証と自動変換（大文字小文字の正規化、記号の置換など）。
  - `description` フィールドの品質チェック（機能、使用タイミング、トリガーキーワードの包含）。
- **ベストプラクティスの適用**:
  - `SKILL.md` は500行以内に抑え、超過する場合は自動的に `references/` 以下のファイルに詳細を分割（Progressive Disclosureの徹底）。
  - ファイル参照パスの深さ制限（相対パス・1階層以内）の検証。
- **セキュアなSkill生成**:
  - インジェクション攻撃の防止チェック、パストラバーサル参照の拒否。
  - 外部ネットワークへの接続を含むスクリプトを生成する前の警告機能。

## ディレクトリ構成

本リポジトリは以下の構成になっています。

```text
.
├── SKILL.md                 # Skill Creator自身のメインプロンプト・定義ファイル
└── references/              # Skill Creatorが参照するガイドラインとテンプレート
    ├── best-practices-summary.md  # ベストプラクティスの要約
    ├── examples.md                # 入力・出力と自動変換の例
    ├── guidelines.md              # 詳細なガイドラインとエラーハンドリング
    ├── skill-template.md          # 生成されるSKILL.mdのテンプレート
    └── validation-checklist.md    # 生成後の全13項目のバリデーション基準
