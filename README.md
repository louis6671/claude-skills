# Claude Code 自訂技能庫

Louis 的 Claude Code 自訂斜線命令。

## 安裝方式

在任何一台電腦上，將本 repo clone 後，把技能目錄複製或軟連結到 Claude Code 的 skills 資料夾：

```bash
git clone https://github.com/louis6671/claude-skills.git ~/claude-skills
```

然後將各技能資料夾複製到：
```
~/.claude/plugins/marketplaces/anthropic-agent-skills/skills/
```

例如：
```bash
cp -r ~/claude-skills/namefilm ~/.claude/plugins/marketplaces/anthropic-agent-skills/skills/
```

## 技能清單

### /namefilm
提供影片資料夾路徑，自動產生 HTML 集數清單。
- 支援多季結構（s1/s2/…）→ 依季分組，顯示 `[SXX.EYY]` + 集數名稱
- 支援單層編號結構 → 直接列編號與名稱
- 輸出深色主題 HTML，風格統一
