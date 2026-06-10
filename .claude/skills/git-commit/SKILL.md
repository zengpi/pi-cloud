---
name: git-commit
description: Use when generating git commit messages for this project, before running git commit
---

# Git 提交规范

## 格式

```
<type>(<scope>): <description>
```

## type 取值

| type | 用途 |
|------|------|
| feat | 新功能 |
| fix | 修复 bug |
| refactor | 重构 |
| docs | 仅文档变更 |
| chore | 构建/依赖/配置调整 |

## 规则

- `description` 以动词开头（新增、修复、重构、更新、移除）
- `scope` 为受影响的模块名（如 pi-cloud-system、pi-cloud-auth、pi-cloud-gateway）
- 变更跨多个模块且无明确主次时，省略 scope：`feat: 新增用户分页接口`
- 末尾不加句号

## 示例

```
feat(pi-cloud-system): 新增用户分页接口
fix(pi-cloud-auth): 修复 token 刷新问题
refactor(pi-cloud-gateway): 重构路由匹配逻辑
docs: 更新 README 使用说明
chore: 升级 Spring Boot 至 3.4.0
```

## 流程

1. 执行 `git status` 和 `git diff --staged` 了解变更内容
2. 执行 `git log --oneline -5` 查看近期提交风格
3. 根据变更性质确定 type
4. 根据涉及模块确定 scope
5. 编写 description：说明改了什么、为什么改
6. 提交信息不附加 Co-Authored-By 签名
7. 将提交信息展示给用户确认后再提交
