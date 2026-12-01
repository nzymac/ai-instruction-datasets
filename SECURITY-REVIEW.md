# 安全审查报告（SECURITY-REVIEW）

**审查对象**：`ai-instruction-datasets` ← [jianzhnie/awesome-instruction-datasets](https://github.com/jianzhnie/awesome-instruction-datasets) @ `4d47c053028d599978e565d0b7e04ed828a96fc0`
**审查日期**：2026-12-01
**审查结论**：🟢 低风险 / 🟡 数据许可与隐私

## 审查范围

2 个 Markdown 索引 + LICENSE，无代码、无数据文件本体。

## 扫描方式

1. 全量文本模式匹配：硬编码密钥（AWS/GitHub/Slack/Google/Stripe/Telegram/OpenAI/私钥块/URL 内嵌凭据等 11 类规则）
2. 危险行为模式：`curl|bash`、`wget|sh`、`base64 -d|sh`、`eval/exec`、`os.system`、`shell=True`、`pyautogui`、证书校验关闭、反弹 shell、crontab/systemd 持久化、启动文件篡改
3. 外联域名提取与分类（数据外传端点、追踪广告、可疑 TLD、挖矿、CDN 分发）
4. 安装钩子核查：npm `pre/postinstall`、`setup.py` 自定义命令、Dockerfile 远程脚本、GitHub Actions 权限与 secrets 使用
5. 依赖清单核查：`requirements.txt` / `package.json` / `setup.py`
6. 人工复核命中的每个高危项（区分真实风险与模式误报）

## 发现

- 纯文档索引仓库，指向 HuggingFace、ModelScope、GitHub、arXiv 等公开数据集条目，不含任何数据文件、不含下载脚本。
- Apache-2.0 许可，允许再分发。
- 索引本身无风险，但**每个被索引的数据集各有独立许可**：商用、隐私条款、是否允许再分发需逐个核对，原仓库的 Apache-2.0 不传递给下游数据。
- 本仓库**不下载**任何数据集本体，避免引入未经审查的大体积文件与潜在脏数据。

## 移植时已执行的动作

- Apache-2.0 LICENSE 原样保留。
- 仅保留索引，不搬运数据。

## 使用建议与残留风险

- 使用前逐个确认数据集的许可协议与引用要求。
- 涉及个人隐私或敏感内容的数据集，遵守使用协议与当地法规，不做未授权商用。

---
*本报告由自动化扫描 + 人工复核生成；扫描脚本与原始结果留存于本地迁移工作目录。*
