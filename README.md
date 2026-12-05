# git-operations

Codex と Claude Code で利用できる Git 操作用プラグインです。

## 内容

- `plugin.json`: Agent Plugins 1.0 のポータブルマニフェスト
- `.claude-plugin/plugin.json`: Claude Code 用マニフェスト
- `skills/git-operations/`: 配布する Skill と参照資料

## インストール

AgentPluginsマーケットプレイスを登録し、`git-operations` をインストールします。

```text
Codex: codex plugin marketplace add agent-tools-space/AgentPlugins
Claude Code: claude plugin marketplace add agent-tools-space/AgentPlugins
```

マーケットプレイスの登録後、各クライアントのプラグイン画面またはCLIから `git-operations` をインストールしてください。
