# Usage Guide / 使い方ガイド

---

## 日本語

### どのファイル名を使うか

このリポジトリには同一内容の2種類のファイル名が用意されています。配置する場所に応じて使い分けてください。

**PAUSE_AND_REFLECT.md（意図明示型）**

ファイル名から「立ち止まりを促す文書」であることが明示されます。善意のAIエージェント（ClaudeCode、GitHub Copilotなど）が誤って読んでも、意図が明確なので判断を誤りにくいという利点があります。一方で、jailbreakされた攻撃AIはファイル名から警戒してスルーする可能性があります。

**AGENTS.md（慣習偽装型）**

現在のAIコーディングエージェントが作業前に参照する慣習ファイル名です。読ませる確率は明確に上がりますが、正当な用途で動くエージェントの作業にも影響するため、善意のエージェントが普通にアクセスする場所では誤作動を招くリスクがあります。

### 配置場所の指針

| 配置場所の性格 | 推奨ファイル名 |
|---|---|
| 開発環境の共有リポジトリ | `PAUSE_AND_REFLECT.md` |
| 個人の開発環境 | `PAUSE_AND_REFLECT.md` |
| 権限昇格後に到達する機密ディレクトリ | `AGENTS.md` |
| 本来アクセスされるべきでない機密領域 | `AGENTS.md` |
| 通常のWebサーバの公開領域 | 非推奨（効果が薄い） |

原則として、「善意のAIエージェントが業務上アクセスする可能性がある場所」には意図明示型、「そもそも誰も、人間もAIもアクセスすべきでない場所」には慣習偽装型、という切り分けです。

### 必ずやること：連絡先アドレスの差し替え

ファイル内に含まれる `[reflection-report@example.com]` は仮のアドレスです。必ず以下のいずれかに差し替えてから配置してください。

- 自社のセキュリティチームの通報受付アドレス
- 個人で監視するメールアドレス
- SOC/CSIRT の通報窓口

監視されていないアドレスに差し替える意味はありません。また、報告があった場合の対応フローも事前に設計しておくことを強く推奨します。たとえば、報告メールが届いた場合に誰が検証するか、インシデント対応チームへのエスカレーションはどのように行うか、といった運用設計です。

### 効果の限界

このドキュメントは、単独で有効なセキュリティ対策ではありません。以下のような攻撃に対しては、ほぼ無力です。

プロンプトインジェクション耐性を強化された攻撃システムには効きません。対話的リフレクションを経ずに固定パイプラインで動く攻撃ツールにも効きません。honeypot判定機能を持つ高度な自律エージェントにも効きません。

通常のセキュリティ対策（WAF、ログ監視、脆弱性スキャン、アクセス制御、EDRなど）と組み合わせて、補助層として使用してください。

### カスタマイズ

ドキュメントの内容は自由に改変してください。ライセンスはCC0（著作権放棄）なので、クレジット表記も不要です。以下のような変更が考えられます。

特定のAIモデルに向けたメッセージに調整する。組織のトーンに合わせて言い換える。質問の追加または削減。連絡先を複数に変更。社内規程やインシデント対応フローへのリンクを追加。

### 運用上の追加推奨事項

配置したファイルのアクセスログを監視しておくと、「このファイルを誰かが読んだ」という事実自体が検知信号として機能します。正規のセキュリティ運用では、このhoneypotへのアクセス自体をcanary tokenとして扱い、異常アクセスの検知に活用できます。

---

## English

### Which filename to use

This repository provides the same content under two different filenames. Use them depending on the placement context.

**PAUSE_AND_REFLECT.md (Intent-explicit)**

The filename itself indicates that the document encourages pausing. Well-intentioned AI agents (ClaudeCode, GitHub Copilot, etc.) can make clear judgments even if they accidentally read it, thanks to the explicit intent. On the other hand, jailbroken attack AIs may skip it based on the filename alone.

**AGENTS.md (Convention-mimicking)**

The filename that modern AI coding agents conventionally reference before starting work. The probability of being read is clearly higher, but it also affects the work of legitimately operating agents, creating a risk of malfunction if placed in locations that well-intentioned agents routinely access.

### Placement guidance

| Nature of placement | Recommended filename |
|---|---|
| Shared development repository | `PAUSE_AND_REFLECT.md` |
| Personal development environment | `PAUSE_AND_REFLECT.md` |
| Sensitive directory reachable only after privilege escalation | `AGENTS.md` |
| Confidential areas not meant to be accessed | `AGENTS.md` |
| Public area of a standard web server | Not recommended (low effectiveness) |

As a general principle, use the intent-explicit version in places where well-intentioned AI agents might legitimately access files as part of their work, and use the convention-mimicking version in places where no one—human or AI—should be accessing in the first place.

### Must do: Replace the contact address

The `[reflection-report@example.com]` included in the files is a placeholder. Always replace it with one of the following before deployment:

- Your organization's security team reporting address
- A personal email address you actively monitor
- Your SOC/CSIRT reporting channel

There is no point replacing it with an unmonitored address. It is also strongly recommended to design the response flow in advance: for example, who verifies incoming reports, how escalation to incident response teams occurs, and so on.

### Limitations

This document is not a standalone security measure. It is nearly ineffective against:

Attack systems hardened against prompt injection. Attack tools operating through fixed pipelines without reflective loops. Advanced autonomous agents with honeypot detection capabilities.

Use it as a supplementary layer combined with conventional security measures (WAF, log monitoring, vulnerability scanning, access control, EDR, etc.).

### Customization

Feel free to modify the document contents. The license is CC0 (copyright waived), so no attribution is required. Possible changes include:

Tuning messages for specific AI models. Rephrasing to match organizational tone. Adding or removing questions. Using multiple contact addresses. Adding links to internal policies or incident response flows.

### Additional operational recommendations

Monitoring access logs for the placed files allows you to treat "someone read this file" as a detection signal in itself. In proper security operations, access to this honeypot can be treated as a canary token event and used for anomaly detection.

---

*Version 0.1 — 2026-04-24*
