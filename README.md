# zhtw-linter — pi Skill

正體中文校正指令集，供 AI 編程助手使用（支援 [pi](https://github.com/mariozechner/pi-coding-agent)、[Claude Code](https://docs.anthropic.com/en/docs/claude-code)、[Cursor](https://www.cursor.com/)）。

自動偵測並修正 AI 生成的中文文字中常見的大陸用語滲透問題，包括：

- **跨海峽詞彙**（1131 條）：軟件→軟體、默認→預設、代碼→程式碼
- **標點符號**：半形→全形（`,`→`，`、`""`→`「」`）
- **異體字**：裏→裡、綫→線、着→著（依教育部標準）
- **政治用語中性化**：祖國→中國、內地→中國大陸
- **品牌大小寫**：javascript→JavaScript、github→GitHub
- **簡體轉正體**（S2T）：字元轉換 + 詞彙正規化一步完成

## 安裝

### pi

將 `SKILL.md` 複製到 pi 的 skills 目錄：

```bash
# 複製到使用者級 skills
cp SKILL.md ~/.pi/agent/skills/zhtw-linter/SKILL.md

# 或複製到專案級 skills
cp SKILL.md .pi/skills/zhtw-linter/SKILL.md
```

### 自動安裝 CLI

Skill 首次使用時，若偵測到系統尚未安裝 `zhtw-mcp` CLI，會自動從原始碼編譯安裝至 `~/.local/bin/zhtw-mcp`。

**前置需求**：

- Git
- Rust stable 1.91+（`rustup` 安裝：https://rustup.rs）
- Python 3

若你偏好手動安裝：

```bash
git clone https://github.com/sysprog21/zhtw-mcp.git
cd zhtw-mcp
make && make install
```

### Claude Code

將 `SKILL.md` 的內容加入 Claude Code 的自訂指令中：

```bash
# 方法一：加到使用者級指令（所有專案生效）
cat SKILL.md >> ~/.claude/CLAUDE.md

# 方法二：加到專案級指令（僅當前專案生效）
cat SKILL.md >> CLAUDE.md
```

> **提示**：若尚未安裝 `zhtw-mcp` CLI，Claude Code 會根據指令中的自動安裝流程自行編譯安裝。

### Cursor

將 `SKILL.md` 的內容加入 Cursor 的 Rules 中：

```bash
# 方法一：加到使用者級 Rules（所有專案生效）
cat SKILL.md >> ~/.cursor/rules/zhtw-linter.md

# 方法二：加到專案級 Rules（僅當前專案生效）
mkdir -p .cursor/rules
cat SKILL.md >> .cursor/rules/zhtw-linter.md
```

> **提示**：若尚未安裝 `zhtw-mcp` CLI，Cursor 會根據指令中的自動安裝流程自行編譯安裝。

## 使用方式

安裝完成後，在 AI 編程助手中直接對話即可觸發：

```
> 幫我校正這個檔案的中文
> 把這段文字轉成正體中文
> lint 一下 docs/ 資料夾
> 這段文字有沒有簡體用語？
```

### 常用指令範例

```bash
# 檢查檔案
zhtw-mcp lint README.md

# 自動修正
zhtw-mcp lint README.md --fix

# 預覽修正（不寫入）
zhtw-mcp lint README.md --fix --dry-run

# 校正文字片段
echo "這個軟件的默認設置很好" | zhtw-mcp lint -- --fix

# 簡體轉正體
echo "这个软件的默认设置很好" | zhtw-mcp convert --

# 指定設定檔
zhtw-mcp lint file.md --profile strict_moe
```

### 設定檔（Profiles）

| 設定檔 | 用途 |
|--------|------|
| `default` | 一般文件（跨海峽詞彙、標點、大小寫、政治用語） |
| `strict_moe` | 正式公文（加入異體字、臺/台地名強制） |
| `ui_strings` | 軟體介面（放寬半形冒號、停用文法檢查） |
| `editorial` | AI 寫作審閱（基礎規則 + AI 填充語偵測） |

## 原始來源

此專案基於 **[sysprog21/zhtw-mcp](https://github.com/sysprog21/zhtw-mcp)** 建構。

zhtw-mcp 是一個依據台灣教育部標準的正體中文語言校正器，內建 1200+ 條詞彙規則及 15 條大小寫規則，涵蓋：

- [《重訂標點符號手冊》修訂版](https://language.moe.gov.tw/001/upload/files/site_content/m0001/hau/c2.htm) — 標點符號
- [《國字標準字體》](https://language.moe.gov.tw/001/Upload/files/SITE_CONTENT/M0001/STD/F4.HTML) — 字形標準
- [OpenCC](https://github.com/BYVoid/OpenCC) TWPhrases/TWVariants — 跨海峽詞彙正規化

## 授權條款

本專案採用 **MIT License** 授權，完整條款請參閱 [LICENSE](./LICENSE)。
