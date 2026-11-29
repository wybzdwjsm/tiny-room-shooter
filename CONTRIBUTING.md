# 贡献与开发规范

欢迎提交 Issue 与 Pull Request。为保持 Unity 仓库整洁与可维护性，请遵循以下规范：

## 1. 分支与提交规范（Conventional Commits）

提交信息格式：`<type>(<scope>): <subject>`

- `feat`: 新功能（如 `feat(player): add dash with invincibility frames`）
- `fix`: 修复 Bug（如 `fix(modifier): restore missing damage value on dmg_fr`）
- `refactor`: 重构（如 `refactor(run): extract wave director from RunManager`）
- `docs`: 文档更新（如 `docs(readme): add architecture diagram`）
- `chore`: 构建、CI 或工具链配置

## 2. Unity 协作注意事项

- **严禁在 Unity 外部直接移动或重命名 `Assets/` 下的脚本与资源**，否则会导致 `.meta` GUID 丢失与场景引用断链。
- 每次新增脚本或资源时，请一并提交对应的 `.meta` 文件。
- 保持 `System.Random(seed)` 为唯一随机源，不要在玩法逻辑中引入 `UnityEngine.Random`。
- 不要在游戏逻辑中修改 `Time.timeScale`；暂停与冻结请接入现有门控机制。

## 3. 代码风格

- 遵循根目录 `.editorconfig`（UTF-8、4 空格缩进）。
- 新增词条优先通过 `ModifierTable` 数据配置，避免在战斗脚本中硬编码特判。
