# Eric Skills

![A content workflow from diagnosis to a publish-ready draft](assets/readme/businessskills-hero.svg)

> A Chinese-language toolkit for diagnosing business ideas and shaping Xiaohongshu content.

Eric Skills is a collection of agent skills adapted from the open-source `dbskill` project. It adds Eric-specific diagnosis and writing workflows while keeping the original project attribution.

## Main workflows

| Skill | Use |
|---|---|
| `/eric` | Route a request to the right tool |
| `/eric-diagnosis` | Diagnose a business model |
| `/eric-benchmark` | Filter and compare references |
| `/eric-content` | Review source material or draft content |
| `/eric-hook` and `/eric-xhs-title` | Shape a video opening and title |
| `/eric-action` and `/eric-deconstruct` | Work through execution or clarify a concept |

The repository also includes a chatroom skill and an upgrade workflow. Open it in a compatible coding agent and invoke a skill by its slash command.

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
