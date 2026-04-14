---
name: Tool schema rules
description: Tool（外部操作）定義ファイルに適用するスキーマルール
applyTo:
  - ".claude/mcp/**"
---
- Tool は「外部操作」であり、実行可能性・権限・冪等性を必ず定義する。
- `executable` フィールドで実行可能性（実行条件・必要なランタイム・バイナリパス）を明記する。
- `permissions` フィールドで必要な権限（読み取り/書き込み/実行、対象スコープ）を最小権限原則に従って列挙する。
- `idempotent` フィールドで冪等性を `true` / `false` で明示し、`false` の場合はその理由と代替策を記述する。
- Secrets・トークン・PII を Tool 定義ファイルに直接記載しない。環境変数または Vault 参照で注入する。
- `permissions` は必要最小限にとどめ、過剰な権限付与は禁止。
- 擬似コード・未完成コード・TODO 残しは禁止。完全な構造のみ許可する。
