# 安全策略 / Security Policy

## 报告漏洞

请**不要**在公开 issue、讨论区或 PR 中披露安全漏洞。

请通过 GitHub 的私密漏洞报告提交：打开仓库的 **Security → Report a vulnerability**。报告中请尽量包含：

- 受影响的版本或提交号；
- 复现步骤或概念验证；
- 影响范围，例如能否绕过授权、伪造智能体身份、篡改审计或泄露数据。

我们会在 7 天内确认收到，并在修复发布后致谢报告者（如你愿意署名）。

Please report vulnerabilities privately via **Security → Report a vulnerability** on GitHub, not in public issues. We aim to acknowledge reports within 7 days.

## 支持的版本

只有 `main` 分支的最新代码会接收安全修复。

## 重点关注的问题

以下问题我们视为高优先级：

- 绕过“策略判定 → 客户授权 → 执行合约 → 独立核验”路径执行资金操作；
- 让大模型或任意智能体自行授权，或伪造、重放客户授权与强验证；
- 冒充智能体、篡改或重放智能体间的签名消息，伪造交接证据；
- 篡改审计哈希链或 Merkle 检查点而不被发现；
- 让余额、流水、卡号、验证码或他人填写的文本进入大模型提示词；
- 安全档位被静默降级。

## 已知边界

TRUSTA 默认运行在本地虚拟银行沙箱，演示模式下短信验证码为模拟通道。密钥托管、客户身份认证、外部信任根等生产化问题，以及完整的已知风险清单，见 [docs/security-assessment.md](docs/security-assessment.md)。这些已公开的限制本身不需要再作为漏洞报告，但欢迎提出改进方案。

在接入真实银行与真实资金之前，部署方需要自行完成第三方安全测试与合规评估。
