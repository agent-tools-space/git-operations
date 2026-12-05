# git-operations

Codex と Claude Code で利用できる Git 操作用プラグインです。

## 内容

- `plugin.json`: Agent Plugins 1.0 のポータブルマニフェスト
- `.claude-plugin/plugin.json`: Claude Code 用マニフェスト
- `skills/git-operations/`: 配布される Skill とその参照資料
- ルートの `SKILL.md` と `references/`: 既存のSkill配布形態との互換性を保つ正本

Skill本文と参照資料を変更した場合は、プラグイン用の `skills/git-operations/` にも同じ変更を反映してください。

## インストール

AgentPluginsマーケットプレイスを登録し、`git-operations` をインストールします。

```text
Codex: codex plugin marketplace add agent-tools-space/AgentPlugins
Claude Code: claude plugin marketplace add agent-tools-space/AgentPlugins
```

マーケットプレイスの登録後、各クライアントのプラグイン画面またはCLIから `git-operations` をインストールしてください。
