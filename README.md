# /feishu-sheet — Claude Code Feishu Spreadsheet Skill

通过对话在飞书创建和管理电子表格——建表、写数据、加公式、设数据验证、多 sheet 管理。

## 效果

告诉 Claude Code 你需要什么表格，它会自动在飞书上创建电子表格、填入数据、设置公式和下拉列表。支持按分类创建多个 sheet 并自动生成汇总表。不需要手动打开飞书一个个填格子，也不需要记飞书 API 的参数格式。

## 安装

1. 复制 `SKILL.md` 到 `~/.claude/skills/feishu-sheet/`
2. 确保已安装 `lark-cli`（`npm i -g @larksuite/cli`）并完成认证（`lark-cli auth login --recommend`）

## 使用

```bash
# 创建带表头的表格
/feishu-sheet 项目进度表

# 按分类创建多 sheet + 汇总
/feishu-sheet 按部门分类的员工表，加个汇总

# 给已有表格加下拉列表
# 提供表格 URL + 描述操作
```

## 流程

1. 解析意图（创建 / 写入 / 加公式 / 设验证 / 管理 sheet）
2. 确认操作内容
3. 调用 lark-cli sheets API 执行
4. 返回表格链接 + 操作结果

## 关键经验

- **公式必须用对象格式**：`{"type":"formula","text":"=SUM(A1:A10)"}` 而不是纯字符串
- **数据验证用原生 API**：`lark-cli api POST .../dataValidation`
- **批量增删 sheet**：`sheets_batch_update` API
- **@ mention 不支持**：电子表格 API 无法写入 @，需手动操作

## 配合使用

- `lark-sheets` skill：底层电子表格操作语法
- `lark-shared` skill：认证和权限管理
- `/feishu-doc`：如果要创建的是文档而不是表格

## License

MIT
