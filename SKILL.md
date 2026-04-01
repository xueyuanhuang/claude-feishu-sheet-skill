# Feishu Sheet

> 通过对话在飞书创建和管理电子表格——建表、写数据、加公式、设数据验证、多 sheet 管理

## Trigger

- `/feishu-sheet [描述]`
- "帮我建个飞书表格"
- "在飞书上创建电子表格"
- "更新飞书表格"
- 用户表达想创建或操作飞书电子表格的意图

## Input

- **创建**：`/feishu-sheet 高校联系表` → 用描述作为标题主题
- **操作已有表格**：提供飞书表格 URL + 操作指令（加数据、加公式、新增 sheet 等）
- **无参数**：从对话上下文中识别需要表格化的数据

## Pipeline

### Step 1: 解析意图

判断操作类型：

| 意图 | 动作 |
|------|------|
| 创建新表格 | Step 2a |
| 向已有表格写入数据 | Step 2b |
| 添加/修改公式 | Step 2c |
| 设置数据验证（下拉列表） | Step 2d |
| 管理 sheet（增删、重命名） | Step 2e |

识别后向用户确认：
```
准备操作飞书表格：

📊 操作：[创建/写入/加公式/设验证/管理sheet]
📄 标题：[表格标题]_[YYYYMMDD]_XYH
📝 内容：[一句话描述]

确认？
```

### Step 2a: 创建表格

```bash
lark-cli sheets +create \
  --title "[标题]_[YYYYMMDD]_XYH" \
  --headers '[表头 JSON 数组]' \
  --data '[数据 JSON 二维数组]' \
  --as user
```

可选参数：
- `--folder-token`：指定文件夹

### Step 2b: 写入数据

```bash
# 覆盖写入
lark-cli sheets +write \
  --spreadsheet-token "TOKEN" \
  --sheet-id "SHEET_ID" \
  --range "A1:D10" \
  --values '[数据 JSON 二维数组]' \
  --as user

# 追加行
lark-cli sheets +append \
  --spreadsheet-token "TOKEN" \
  --sheet-id "SHEET_ID" \
  --values '[数据 JSON 二维数组]' \
  --as user
```

### Step 2c: 添加公式

**关键：公式必须用对象格式，不能用纯字符串！**

```bash
# 正确写法 ✅
lark-cli sheets +write \
  --spreadsheet-token "TOKEN" \
  --sheet-id "SHEET_ID" \
  --range "B2" \
  --values '[[{"type":"formula","text":"=COUNTIF(A:A,\"清华\")"}]]' \
  --as user

# 错误写法 ❌（会显示为纯文本）
--values '[["=COUNTIF(A:A,\"清华\")"]]'
```

飞书 API 支持的数据类型：

| 类型 | 格式 |
|------|------|
| 字符串 | `"hello"` |
| 数字 | `123` |
| 公式 | `{"type":"formula","text":"=SUM(A1:A10)"}` |
| 链接 | `{"type":"url","text":"显示文本","link":"https://..."}` |
| @人 | `{"type":"mention","text":"user@example.com","textType":"email"}` |

### Step 2d: 设置数据验证（下拉列表）

```bash
lark-cli api POST \
  "/open-apis/sheets/v2/spreadsheets/TOKEN/dataValidation" \
  --data '{
    "range": "SHEET_ID!A2:A200",
    "dataValidationType": "list",
    "dataValidation": {
      "conditionValues": ["选项1","选项2","选项3"],
      "options": {
        "multipleValues": false,
        "highlightValidData": false,
        "colors": []
      }
    }
  }' --as user
```

### Step 2e: 管理 Sheet（增删）

```bash
# 批量添加 sheet
lark-cli api POST \
  "/open-apis/sheets/v2/spreadsheets/TOKEN/sheets_batch_update" \
  --data '{
    "requests": [
      {"addSheet": {"properties": {"title": "Sheet名", "index": 0}}},
      {"addSheet": {"properties": {"title": "Sheet名2", "index": 1}}}
    ]
  }' --as user

# 删除 sheet
lark-cli api POST \
  "/open-apis/sheets/v2/spreadsheets/TOKEN/sheets_batch_update" \
  --data '{
    "requests": [
      {"deleteSheet": {"sheetId": "SHEET_ID"}}
    ]
  }' --as user
```

### Step 3: 获取表格信息

操作前如需确认表格结构：

```bash
# 查看表格信息（含所有 sheet 的 ID 和标题）
lark-cli sheets +info --spreadsheet-token "TOKEN" --as user

# 读取单元格内容
lark-cli sheets +read --spreadsheet-token "TOKEN" --sheet-id "SHEET_ID" --range "A1:G10" --as user
```

### Step 4: 返回结果

```
操作完成

📊 [表格标题]
🔗 [表格 URL]
📝 [操作摘要：创建了几个sheet/写入了几行数据/添加了什么公式]
```

## Rules

1. **文件名格式**：`主题_YYYYMMDD_XYH`，日期用当天，作者缩写 XYH
2. **默认位置**：Drive 根目录
3. **公式必须用对象格式**：`{"type":"formula","text":"=..."}` 是飞书 API 正确写入公式的唯一方式，纯字符串会被当成文本
4. **跨 sheet 引用**：公式中用 `Sheet名!范围` 格式，如 `=COUNTA(清华!A2:A100)`
5. **确认再操作**：Step 1 等用户确认后再执行，避免误操作
6. **写入限流**：飞书 API 每应用每租户 100 次/秒，批量操作注意节奏
7. **@ mention 限制**：电子表格 API 不支持写入 @ mention，需用户手动操作
8. **获取 sheet_id**：操作已有表格前，先用 `+info` 获取 sheet_id
9. **数据验证用原生 API**：lark-cli sheets 没有封装数据验证，需用 `lark-cli api POST` 调原生接口
10. **依赖 lark-sheets skill**：基础操作语法参见 `~/.claude/skills/lark-sheets/SKILL.md`

## Error Handling

| Situation | Action |
|-----------|--------|
| 对话中没有需要表格化的数据 | 提示用户指定表头和内容 |
| lark-cli 未配置 | 提示运行 `lark-cli config init` |
| 认证过期 | 提示运行 `lark-cli auth login --recommend` |
| TLS handshake timeout | 等待几秒重试，飞书 API 偶发网络问题 |
| 公式显示为文本 | 检查是否用了对象格式 `{"type":"formula","text":"=..."}` |
| 数据验证 API 失败 | 检查 range 格式是否为 `sheetId!A2:A200` |
| 同名表格已存在 | 飞书允许同名，直接创建；提示用户可能重复 |
| sheet 名包含特殊字符 | 避免使用引号、方括号等，用纯中英文 |

## Examples

**示例 1：创建带表头的表格**
```
用户：/feishu-sheet 项目进度表
Claude：确认标题和表头 → 创建表格 → 返回链接
```

**示例 2：多 sheet 管理**
```
用户：帮我按部门创建不同的 sheet，加个汇总
Claude：确认部门列表 → 批量创建 sheet → 写入表头和数据 → 汇总表加 COUNTA 公式 → 返回链接
```

**示例 3：给已有表格加下拉列表**
```
用户：把 A 列设成只能选这几个选项：进行中、已完成、已取消
Claude：获取表格 sheet_id → 调用 dataValidation API → 确认生效
```

**示例 4：添加公式**
```
用户：在 B 列统计 A 列每个类别的数量
Claude：用 COUNTIF 公式，对象格式写入 → 确认自动计算生效
```
