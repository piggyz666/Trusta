## 改了什么 / What changed

<!-- 一两句话说明改动和原因 / One or two sentences on what and why -->

## 检查项 / Checklist

- [ ] 全量测试通过（`python -m pytest -q`）/ Full test suite passes
- [ ] 新行为有对应测试 / New behaviour is covered by tests
- [ ] 资金写操作仍只经过“策略 → 授权 → 执行合约 → 核验”路径，模型不能授权 / Money-moving actions still go only through policy → authorisation → contract → verification; the model cannot authorise
- [ ] 没有让敏感数据或他人填写的文本进入大模型 / No sensitive data or third-party text reaches the LLM
- [ ] 用户可见的改动已更新文档和更新日志（中英文）/ User-facing changes are documented (zh + en) and in the changelog
- [ ] 改了前端的话，已重新构建并提交 `frontend/dist` / Rebuilt and committed `frontend/dist` if the frontend changed
- [ ] 没有提交密钥、令牌、数据库或真实客户数据 / No secrets, tokens, databases or real customer data
