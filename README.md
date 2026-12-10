# ExamOS —— 多智能体考试复习规划系统

个人独立研发项目，「交我创」智能体创新大赛参赛作品（自由选题赛道）。

ExamOS 面向大学生多课程并行备考的真实场景：导入课程与考试安排后，系统分析考试范围、评估知识漏洞，
在有限复习时间内完成多课程时间分配，并根据每日真实执行情况动态重规划，形成
「计划 → 执行 → 反馈 → 重规划」的完整复习闭环。

## 核心功能

| 模块 | 说明 |
|---|---|
| 考试分析 Agent | 将考试范围自然语言文本抽取为结构化课程规格（LLM 抽取 + 确定性校验），支持致远一号 LLM，缺配置自动回退规则解析 |
| 规划 Agent | 接入确定性排程引擎（`scheduler.py`）：D/M/W/U 四因子风险评分、边际收益贪心分配、必修任务优先、剩余风险报告 |
| 进度监控 Agent | 显著性阈值 + 分信号冷却机制，识别真正需要干预的进度偏差 |
| 动态重规划 | 执行反馈回补剩余工作量，释放未执行时间块，自动生成 v2 计划与差异报告 |
| 学生建模 | 事件溯源学习档案、证据校准掌握度（V 因子）、五态知识保持状态机、基于不确定性的能力验证触发 |
| 社区学习证据内核 | 带同意/审核门禁的社区证据映射，为掌握度估计提供自然发生的学习行为证据 |
| 诊断 / 辅导 Agent | RAG 检索错题语料辅助诊断；Skill 驱动的自适应辅导 |

LLM 仅负责解释与文本抽取，排程结果的时间与优先级全部由确定性算法计算，不可被 LLM 篡改。

## 快速开始

```bash
pip install -r requirements.txt   # 仅依赖 streamlit，后端逻辑全部使用标准库

streamlit run examos_app.py       # 启动五页面 Web 前端（课程与考试 / 复习计划 / 执行反馈 / 诊断与画像）
python scripts/seed_demo.py       # 可选：写入演示数据（基于真实课表的多课程备考场景）

python demo.py                    # 命令行全流程演示（无 streamlit 也能跑）
```

前端通过 `examos_state.py` 状态层管理多日计划演进；演示彩排见 `docs/演示彩排脚本.md`。

## 接入致远一号 / 真实 LLM

复制 `config.example.json` 为 `config.json`，在 `"llm"` 段填入：

```json
"llm": {
  "base_url": "https://models.sjtu.edu.cn/api/v1",
  "api_key": "sk-...",
  "model": "deepseek-chat"
}
```

`llm_client.py` 为 OpenAI 兼容客户端（纯标准库 urllib，读超时 180s 适配致远一号延迟）。
任一配置缺失自动回退 MockLLM；API 调用失败时单次回退并打印警告（不泄露 key），演示永不中断。

## 测试与验证

```bash
python -m unittest discover     # 141 项单元测试与集成测试
python smoke_pages.py           # 前端五个页面冒烟测试（10/10）
```

测试覆盖：风险评分四因子独立性、必修优先与资源约束、任务工作量守恒、
执行反馈回补、动态重规划向滞后课程倾斜、状态机迁移、证据门禁等边界条件。

## 目录结构

```
examos_app.py / pages/    五页面 Streamlit 前端（主入口 examos_app.py）
examos_state.py           前端多日状态层
scheduler.py              ExamOS 确定性排程引擎（风险评分 + 贪心分配 + 重规划）
agents/                   诊断 / 规划 / 辅导 / 考试分析 / 进度监控 Agent + 排程适配器
intelligence/             学生建模（掌握度、保持状态机）/ 能力验证 / 社区证据 / exam_plan 桥接
schemas/ storage/ services/  数据模型、SQLite 持久化、学习事件服务
llm_client.py             OpenAI 兼容 LLM 客户端（致远一号实测连通）
scripts/seed_demo.py      演示数据脚本
docs/演示彩排脚本.md       决赛演示彩排脚本
EXAMOS_2.0.md             开发日志
```

底层复用同一仓库的多智能体基础设施：Orchestrator 状态机调度（`orchestrator.py`）、
MCP 工具层（`mcp_server.py`）、Harness 敏感操作审批（`harness.py`）、
CRISP 上下文工程与三层记忆（`memory.py`）。
