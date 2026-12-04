# 产品初期设计 · early-product-design

一个中文 Codex Skill，从真实使用场景推导首版范围、业务规则、系统边界与验收样例。用 Mermaid 在对话中讨论设计，在交付文档中保留图源；进入实现时采用 TDD。

## 安装与试用

将本仓库克隆到个人 skills 目录。

```sh
git clone https://github.com/fchange/early-product-design.git "${CODEX_HOME:-$HOME/.codex}/skills/early-product-design"
```

示例请求：

> 用 $early-product-design 帮我设计一个小工作室的预约服务。请画出最后一个席位被两人同时预约时的交互，说明数据库如何保证结果，再给出第一条失败测试。

```mermaid
flowchart LR
    A["用户场景"] --> B["规则与失败分支"]
    B --> C["Mermaid 讨论与设计稿"]
    C --> D["可执行的失败测试"]
    D --> E["最小实现与重构"]
```

技能入口为 [SKILL.md](SKILL.md)。本项目使用 [MIT 许可证](LICENSE)。
