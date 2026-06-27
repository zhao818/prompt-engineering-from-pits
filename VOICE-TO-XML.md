# 语音输入 → XML 自动转换

> 铁律四说"用 XML 标签分隔上下文"。但语音输入打不出 `<task>` 这种尖括号标签。
> 这个方案让你继续说人话，AI 自动帮你结构化。

## 怎么用

你正常说话。当你说到以下关键词时，AI 自动提取对应内容并结构化：

| 你说的话（语音输入） | AI 自动转成 |
|-------------------|-----------|
| "目标是汇总施工日志" | `<task>汇总施工日志</task>` |
| "文件在施工日志目录里" | `<input>施工日志/ 目录下12个docx</input>` |
| "输出Excel表格" | `<output_format>Excel .xlsx</output_format>` |
| "检验的话日期要统一格式" | `<acceptance>日期格式统一yyyy-mm-dd</acceptance>` |
| "禁止合并多天记录" | `<forbidden>禁止合并多天记录</forbidden>` |
| "手写看不清就标出来确认" | `<fallback>手写体无法识别→标注，人工确认</fallback>` |

## 完整映射表

| 触发词 | 标签 |
|--------|------|
| 目标是/任务是/帮我... | `<task>` |
| 输入是/材料是/附件... | `<input>` |
| 输出/结果是/做成... | `<output_format>` |
| 验收/检查/确保... | `<acceptance>` |
| 禁止/不要/不能/别... | `<forbidden>` |
| 失败/出问题/不行就... | `<fallback>` |
| 数据/源文件/参考... | `<data>` |
| 规则/约束/前提... | `<rules>` |

## 示例

**你说**：
> "帮我汇总施工日志。文件在施工日志目录，十几个docx。输出Excel。检验就是日期统一格式、按日期排序、空行别删。禁止合并多天。手写看不清的标出来。"

**AI 自动结构化后**：
```xml
<task>汇总施工日志到Excel</task>
<input>施工日志/ 目录下12个 .docx 文件</input>
<output_format>Excel .xlsx</output_format>
<acceptance>①日期格式统一yyyy-mm-dd ②按日期升序 ③空行保留</acceptance>
<forbidden>禁止合并多天记录</forbidden>
<fallback>手写体无法识别→标注，人工确认</fallback>
```

一次对话搞定，不用反复纠偏。
