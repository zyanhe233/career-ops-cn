# Career-Ops CN

基于 [santifer/career-ops](https://github.com/santifer/career-ops) 中文化定制的 Claude Code 求职 Skill 合集。

原版是 AI 驱动的求职系统，包含 14 个技能模式。本项目将核心流程汉化并适配中国求职市场，精简为 7 个独立 Skill，覆盖评估、简历、投递、面试、人脉全流程。

## 可用 Skill

| Skill | 触发词 | 功能 |
|-------|--------|------|
| career-init | `/career-init`、`求职初始化` | 入职引导、系统健康检查 |
| zhaopin-pinggu | `/zhaopin-pinggu`、`评估职位` | 职位评估、批量扫描、Offer 对比 |
| jianli-dingzhi | `/jianli-dingzhi`、`定制简历` | 中文简历定制、PDF 生成 |
| toudi-guanli | `/toudi-guanli`、`投递管理` | 投递追踪、跟进策略、拒信分析 |
| mianshi-beizhan | `/mianshi-beizhan`、`准备面试` | 面试准备、公司深度调研 |
| mianshi-moni | `/mianshi-moni`、`模拟面试` | 技术面/行为面/HR 面模拟 |
| renmai-chuda | `/renmai-chuda`、`人脉触达` | 脉脉/LinkedIn 外联、内推请求 |

## 改进

- 全部 Skill 提示词中文化，适配中国求职语境
- 针对 Boss 直聘、脉脉等国内平台做本地化适配
- 简历模板和面试题库针对中国市场优化
- 精简为 7 个核心 Skill，降低上手复杂度

## 安装

```bash
git clone https://github.com/zyanhe233/career-ops-cn.git
cp -r career-ops-cn/.claude/skills/* ~/.claude/skills/
```

## 使用

在 Claude Code 中输入 Skill 对应触发词即可，例如 `/zhaopin-pinggu` 评估职位。

## 许可证

MIT

## 致谢

[原版 career-ops](https://github.com/santifer/career-ops) by [santifer](https://github.com/santifer)

本项目由 [zyanhe233](https://github.com/zyanhe233) 进行汉化与本地化适配。
