# Changelog

## 0.1.2 - 2026-11-28

- 首份真实审计报告：CMC Research Agent，10 题，gemini-3.5-flash-lite，品牌 0/10（`examples/cmc-research-agent-report.md` / `.json`）
- README 增加真实示例一节，链接到上述报告

## 0.1.1 - 2026-10-24

- LICENSE 版权人改为 ronaldo199054-coder
- README 增加英文一句话介绍，删除已过期的“发布前要改”提示

## 0.1.0 - 2026-10-22

- 骨架：TOML 配置、OpenAI 兼容接口调用、品牌/竞品提及检测
- 输出 Markdown 报告 + 可选 JSON
- `--check-config` 只校验配置不调用接口
- `--dry-run` 用标注过的示例数据跑通全流程，不花钱
