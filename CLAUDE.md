# HR — 中国求职 AI 指挥中心

本项目包含 7 个独立 Claude Code skill，覆盖求职全流程。

## 可用 Skill

| Skill | 触发词 | 功能 |
|-------|--------|------|
| career-init | `/career-init`、`求职初始化`、`帮我开始求职` | 入职引导、系统健康检查 |
| zhaopin-pinggu | `/zhaopin-pinggu`、`评估职位`、`分析这个JD` | 职位评估A-G、自动管道、批量扫描、Offer对比 |
| jianli-dingzhi | `/jianli-dingzhi`、`定制简历`、`生成简历PDF` | 中文简历定制、PDF生成、写作风格校准 |
| toudi-guanli | `/toudi-guanli`、`投递管理`、`查看追踪` | 填表投递、管道追踪、跟进策略、拒信分析 |
| mianshi-beizhan | `/mianshi-beizhan`、`准备面试`、`面试备战` | 面试准备、公司深度调研、学习评估 |
| mianshi-moni | `/mianshi-moni`、`模拟面试`、`拷打我`、`来面试我` | 技术面/行为面/HR面模拟、面试官人格还原、反馈评分 |
| renmai-chuda | `/renmai-chuda`、`人脉触达`、`写联系消息` | 脉脉/LinkedIn外联、内推请求 |

## 共享数据

| 文件 | 用途 |
|------|------|
| `cv.md` | 你的简历（Markdown 格式，所有 skill 共用） |
| `config/profile.yml` | 求职档案（目标职位、薪酬、城市等） |
| `data/applications.md` | 申请追踪表 |
| `data/pipeline.md` | 待处理职位队列 |
| `reports/` | 评估报告存放 |
| `output/` | 生成的简历 PDF |
| `interview-prep/` | 面试故事库、公司调研报告 |
| `templates/` | 简历模板、状态定义等 |
