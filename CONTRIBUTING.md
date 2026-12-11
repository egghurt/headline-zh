# Contributing

欢迎通过 Pull Request 提交优化与修复！

## 开发流程

1. Fork 本仓库并从 `main` 创建功能分支（例如 `feat/improve-mobile-grid` 或 `fix/briefing-spacing`）。
2. 修改 `.hbs` 模板、`assets/css/`、`assets/js/` 或 `locales-local/`。
3. 提交前请运行以下构建与校验命令并确保全部通过：

```bash
npm run build   # 更新 assets/built/ 与 locales/
npm test        # gscan 主题规范检查（0 errors）
```

4. 提交代码并创建 Pull Request（不要将 `dist/`、`.zip`、本地环境变量 `.env*` 或个人测试数据提交到仓库）。
