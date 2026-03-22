---
name: zhtw-linter
description: "正體中文校正 — 使用 zhtw-mcp CLI 自動修正簡體詞彙（軟件→軟體）、標點符號（半形→全形）、異體字（裏→裡）、品牌大小寫。Use when user asks to proofread Chinese, convert to Traditional Chinese, fix Chinese text, lint zh-TW, 校正中文, 轉繁體, or check zh-TW quality — even if they don't explicitly say 'zhtw' or 'lint'."
---

# 正體中文校正器（zhtw-linter）

使用 [sysprog21/zhtw-mcp](https://github.com/sysprog21/zhtw-mcp) CLI 工具進行正體中文校正。
此工具內建 1100+ 條詞彙規則和 15 條大小寫規則，依據台灣教育部標準及台灣在地用語習慣進行校正。

## 前置條件

CLI 二進位檔位於 `~/.local/bin/zhtw-mcp` 或系統 PATH 中。

**若找不到，自動安裝**（需要 Rust stable 1.91+ 及 Python 3）：

```bash
# 自動安裝流程
if ! command -v zhtw-mcp &>/dev/null && [ ! -x "$HOME/.local/bin/zhtw-mcp" ]; then
  echo "zhtw-mcp CLI 未安裝，正在自動安裝..."
  ZHTW_BUILD_DIR="/tmp/zhtw-mcp-build-$$"
  git clone --depth 1 https://github.com/sysprog21/zhtw-mcp.git "$ZHTW_BUILD_DIR"
  cd "$ZHTW_BUILD_DIR" && make && mkdir -p "$HOME/.local/bin" && cp target/release/zhtw-mcp "$HOME/.local/bin/zhtw-mcp" && chmod +x "$HOME/.local/bin/zhtw-mcp"
  rm -rf "$ZHTW_BUILD_DIR"
  echo "zhtw-mcp 安裝完成：$HOME/.local/bin/zhtw-mcp"
fi
```

> **注意**：自動安裝需要 `git`、`cargo`（Rust 1.91+）、`python3`。若環境缺少這些工具，請先安裝後重試。
> 安裝後請確認 `~/.local/bin` 在 PATH 中：`export PATH="$HOME/.local/bin:$PATH"`

## 核心工作流程

根據使用者需求選擇合適的子命令：

### 情境 A：校正檔案

```bash
# 檢查單一檔案（報告問題但不修改）
zhtw-mcp lint README.md

# 檢查多個檔案或整個目錄（遞迴）
zhtw-mcp lint docs/ src/locales/ README.md

# 自動修正（直接寫入檔案）
zhtw-mcp lint README.md --fix

# 預覽修正（不實際修改）
zhtw-mcp lint README.md --fix --dry-run

# 僅檢查自某分支以來變更的檔案
zhtw-mcp lint --diff-from main
```

### 情境 B：校正文字片段（stdin）

用 `--` 表示從 stdin 讀取：

```bash
# 檢查
echo "這個軟件的默認設置很好,信息也很清楚。" | zhtw-mcp lint --

# 自動修正並輸出
echo "這個軟件的默認設置很好,信息也很清楚。" | zhtw-mcp lint -- --fix

# 預覽修正
echo "這個軟件的默認設置很好,信息也很清楚。" | zhtw-mcp lint -- --fix --dry-run
```

### 情境 C：簡體轉正體（S2T 轉換）

`convert` 子命令先做簡→繁字元轉換，再套用完整的 lint/fix 管道來正規化詞彙：

```bash
# 轉換檔案（輸出到 stdout）
zhtw-mcp convert file.md

# 從 stdin 轉換
echo "这个软件的默认设置很好" | zhtw-mcp convert --
```

## 校正設定檔（Profiles）

透過 `--profile` 指定。預設為 `default`。

| 設定檔 | 用途 | 說明 |
|--------|------|------|
| `default` | 一般文件 | 跨海峽詞彙、標點、大小寫、政治用語 |
| `strict_moe` | 正式公文 | 加入異體字（裏→裡）、台→臺地名強制 |
| `ui_strings` | 軟體介面 | 放寬半形冒號、破折號範圍；停用文法檢查 |
| `editorial` | AI 寫作審閱 | 基礎規則 + AI 填充語偵測、語意安全詞檢查 |

```bash
zhtw-mcp lint file.md --profile strict_moe
zhtw-mcp lint file.md --profile editorial
```

## 輸出格式

透過 `--format` 指定：

```bash
# 預設：人類可讀格式
zhtw-mcp lint file.md

# JSON（便於程式處理）
zhtw-mcp lint file.md --format json

# SARIF（CI/CD 整合）
zhtw-mcp lint file.md --format sarif
```

JSON 輸出包含每個問題的 `line`、`col`、`rule_type`、`found`、`suggestions`、`english` 欄位，方便後續處理。

## Markdown 感知

處理 Markdown 檔案時，使用 `--content-type markdown`，會自動跳過 fenced code blocks、inline code 和 HTML blocks：

```bash
zhtw-mcp lint README.md --content-type markdown
```

## 品質閘門（Quality Gate）

透過 `--max-errors` 和 `--max-warnings` 設定上限，適合 CI/CD：

```bash
zhtw-mcp lint docs/ --max-errors 0    # 有任何 error 就失敗
zhtw-mcp lint docs/ --max-warnings 5  # warning 超過 5 就失敗
```

## 基線模式（Baseline）

只報告新增問題，忽略已知問題：

```bash
zhtw-mcp lint docs/ --baseline baseline.json
```

## 規則包（Rule Packs）

領域專用規則疊加層：

```bash
zhtw-mcp pack list                          # 列出已安裝的包
zhtw-mcp pack import medical.json           # 安裝規則包
zhtw-mcp --pack medical lint file.md        # 啟用規則包進行校正
zhtw-mcp --pack medical --pack legal lint . # 多個規則包
```

## 專案設定檔

在專案根目錄建立 `.zhtw-mcp.toml` 設定團隊共用規則：

```toml
profile = "strict_moe"
max_errors = 0
max_warnings = 10
exclude = ["vendor/**", "*.bak"]
packs = ["medical"]
```

## 規則類別速覽

CLI 內建 8 種規則類別：

| 類別 | 說明 | 範例 |
|------|------|------|
| `cross_strait` | 跨海峽詞彙（1131 條） | 軟件→軟體、默認→預設、代碼→程式碼 |
| `punctuation` | 半形→全形標點 | `,`→`，`、`.`→`。`、`""`→`「」` |
| `political_coloring` | 政治用語中性化 | 祖國→中國、內地→中國大陸 |
| `confusable` | 語境易混淆詞 | 函數→函式（程式設計）、循環→迴圈 |
| `variant` | 異體字（MoE 標準） | 裏→裡、綫→線、着→著 |
| `typo` | 錯別字 | 乞業→企業 |
| `proper_noun` | 專有名詞（國名等） | 老撾→寮國、新西蘭→紐西蘭 |
| `case` | 品牌大小寫 | javascript→JavaScript、github→GitHub |

## 使用策略

1. **檔案校正**：優先用 `zhtw-mcp lint <file> --fix --dry-run` 預覽，確認無誤再用 `--fix` 寫入
2. **片段校正**：用 stdin 模式 `echo "..." | zhtw-mcp lint -- --fix` 快速修正
3. **簡轉繁**：用 `zhtw-mcp convert` 一步完成字元轉換 + 詞彙正規化
4. **多檔批次**：用目錄路徑或 `--diff-from` 批量處理
5. **輸出摘要**：校正完成後，向使用者摘要報告修改了哪些類別、多少處
6. **保守原則**：使用者若對特定修正有疑慮，說明該規則的依據（cross_strait / confusable 等），讓使用者決定

## 注意事項

- 程式碼區塊（code blocks、inline code）內的內容不應被校正
- 假朋友（false friends）如「文件」在兩岸意義不同，CLI 已內建保護不會盲目轉換
- 易混淆詞需看語境，若不確定可查看 JSON 輸出中的 `english` 欄位輔助判斷
- 千位分隔符（1,000）、小數（3.14）、版本號不會被誤觸
