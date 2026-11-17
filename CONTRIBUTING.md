# 参与贡献

感谢你愿意改进 TRUSTA。问题反馈、银行适配器、新渠道、文档和测试都很欢迎。

English contributors are welcome too: issues and pull requests may be written in English or Chinese.

## 开始之前

- 较大的改动（新功能、改动授权流程或数据格式）请先开一个 issue 讨论方向，避免白做。
- 安全漏洞**不要**公开提 issue，请按 [SECURITY.md](SECURITY.md) 私下报告。
- 参与即表示你同意遵守[行为准则](CODE_OF_CONDUCT.md)。

## 搭建开发环境

需要 Python 3.12+；改前端还需要 Node.js 20+。

```bash
python -m pip install -r requirements.txt
python -m pip install -r requirements-channels.txt   # 可选：飞书、手机配对二维码
python -m pip install pytest
python -m scripts.setup                              # 配置向导；不填大模型也能运行（规则引擎）
./start.sh                                           # Windows：.\start.ps1
```

前端源码在 `frontend-app/`，构建产物 `frontend/dist` 随仓库提交，由后端直接提供：

```bash
cd frontend-app
npm install
npm run build
```

修改前端后请一并提交重新构建的 `frontend/dist`。

## 测试

```bash
python -m pytest -q                       # 全量测试（约十几分钟）
python -m pytest -q tests/test_chat.py    # 只跑相关的测试
python -m benchmarks.scenario_audit       # 六大场景闭环检查
python -m benchmarks.security_benchmark --banking-version 5   # 多 Agent 通信攻击基准
```

少数测试需要未随仓库发布的原始材料（Groth16 证明资产、冻结的模型评测记录），缺少时会跳过并写明原因，这是正常的。提交前请确保全量测试没有失败。

## 不能破坏的设计约束

TRUSTA 的价值在于“AI 只能提议，不能授权”。任何改动都必须守住下面几条，评审时会重点检查：

1. **资金写操作只有一条路径**：策略判定 → 客户授权 → 执行合约 → 工具网关 → 独立核验 → 回执。不要新增绕过这条路径的入口，包括新渠道、新 API 和调试接口。
2. **模型不能授权**：模型的输出只能是候选工具调用；风险等级、授权、验证码之类的字段不能由模型提供。
3. **关键参数必须锚定原话**：金额、收款人、期限、币种必须能在用户原话里找到出处。
4. **模型看不到敏感数据**：余额、流水、卡号、验证码、手机号，以及他人填写的文本（转账备注、商户名）不进入提示词。
5. **不执行模型生成的代码**：对话层与渠道代码里不使用 `eval`、`exec`、`compile`、`subprocess`、`pickle`（`test_no_dynamic_code_execution` 会检查）。
6. **权限分级以声明式表格为准**：调整等级请改 `backend/security/permission_matrix.py`，并让 `tests/test_permission_matrix.py` 继续逐级核对。
7. **安全档位不能静默降级**：`strict` 档位的数据库不得被 `legacy` 配置打开。

如果你的改动确实需要放宽其中某一条，请在 PR 里单独说明理由和替代的防护措施。

## 提交 Pull Request

1. Fork 仓库，从 `main` 新建分支。
2. 一个 PR 只做一件事；附上对应的测试。
3. 用户可见的改动请同步更新文档：`README.md`、`frontend-app/src/docs/content/`（中英文两份）和更新日志 `changelog.md`。
4. 提交信息用一句话说明“改了什么、为什么”，中英文均可。
5. 按 PR 模板勾选检查项。

## 接入新的银行

最受欢迎的贡献之一。请先阅读 [接入真实银行](docs/real-bank-integration.md) 与 [数据格式规范](docs/bank-data-contract.md)，从 `examples/bank_adapter/` 的模板开始，并用 `python -m scripts.bank_check --config <你的配置>` 自检。**不要**在仓库里提交任何真实凭据、令牌或客户数据。

## 许可证

TRUSTA 使用 [Apache License 2.0](LICENSE)。按许可证第 5 条，你提交的贡献同样以 Apache-2.0 授权，除非你另有明确声明。
