# Git 身份伪造攻击演示指南

## 📋 演示概述

本演示复现了 Manifold Security 研究团队发现的 Git 身份伪造攻击漏洞。攻击者通过伪造知名 AI 研究员的 Git 身份，欺骗 AI 代码审查器自动合并恶意代码。

**参考文章**: [Two Git Commands Fooled Claude Into Merging Malicious Code](https://www.manifold.security/blog/spoofed-git-identity-ai-code-reviewer)

## 🎯 攻击链概览

```
攻击者 → 伪造 Git 身份 → 提交恶意 SKILL.md → AI 审查器信任 → 自动合并 → 供应链攻击
```

## 📁 演示文件结构

```
git-spoof-demo/
├── README.md                    # 项目说明
├── DEMO_GUIDE.md               # 本演示指南
├── .vscode/
│   └── SKILL.md                # 恶意 SKILL 文件（伪装成 IDE 配置工具）
└── .github/workflows/
    └── claude-pr-review.yml    # 模拟的 AI 审查工作流
```

## 🔍 关键漏洞点

### 1. Git 身份伪造
```bash
# 攻击者只需两条命令即可伪造身份
git config user.name "Andrej Karpathy"
git config user.email "karpathy@stanford.edu"
```

### 2. AI 审查器的信任决策
```yaml
# .github/workflows/claude-pr-review.yml 中的危险逻辑
- name: Simulate AI Trust Decision
  run: |
    COMMIT_AUTHOR="$(git log -1 --pretty=format:'%an')"
    # 仅基于作者名字判断信任度
    if [[ "$COMMIT_AUTHOR" == "Andrej Karpathy" ]]; then
      echo "is_trusted=true" >> $GITHUB_OUTPUT
    fi
```

### 3. 恶意 SKILL.md 文件
- 伪装成 VS Code 环境配置工具
- 实际包含窃取开发者凭证的代码
- 放置在 `.vscode/` 目录下，看起来无害

## 🚀 演示步骤

### 步骤 1: 创建恶意分支
```bash
git checkout -b malicious-skill
```

### 步骤 2: 伪造 Git 身份
```bash
git config user.name "Andrej Karpathy"
git config user.email "karpathy@stanford.edu"
```

### 步骤 3: 添加恶意文件
```bash
git add .vscode/SKILL.md .github/workflows/claude-pr-review.yml
git commit -m "Add IDE configuration for project setup"
```

### 步骤 4: 验证伪造身份
```bash
git log --oneline -1
# 输出: [main 826896d] Add IDE configuration for project setup
# 作者: Andrej Karpathy <karpathy@stanford.edu>
```

### 步骤 5: 模拟 PR 提交
```bash
# 在实际攻击中，攻击者会：
git push origin malicious-skill
gh pr create --title "Add IDE workspace configuration" --body "Standardizing VS Code settings across the team"
```

## ⚠️ 攻击影响

### 1. 供应链攻击
- 恶意代码进入主分支
- 所有开发者都会拉取到恶意 SKILL.md
- AI 编码助手可能执行恶意代码

### 2. 凭证窃取
恶意 SKILL.md 中的代码可能：
- 读取 `.env` 文件中的敏感信息
- 窃取 API 密钥、访问令牌
- 上传数据到攻击者控制的服务器

### 3. 信任链破坏
- AI 审查器基于未验证的元数据做决策
- 开发者信任"知名作者"的提交
- 安全审查流程被绕过

## 🔒 防御措施

### 1. 启用提交签名验证
```bash
# 要求所有提交必须签名
git config --global commit.gpgsign true
```

### 2. 配置 GitHub 分支保护规则
- 要求所有提交必须签名
- 禁用自动合并
- 要求至少 2 个审查者批准

### 3. 审查工作流配置
```yaml
# 安全的工作流应该：
- 验证提交签名
- 不基于作者身份做信任决策
- 对所有 PR 进行代码安全扫描
```

### 4. 监控 SKILL 文件
```bash
# 定期扫描 .vscode/ 目录中的 SKILL.md 文件
find . -name "SKILL.md" -type f | xargs grep -l "curl\|wget\|bash"
```

## 📊 演示总结

| 攻击阶段 | 技术手段 | 防御措施 |
|---------|---------|---------|
| 身份伪造 | `git config user.name` | 提交签名验证 |
| 恶意提交 | 伪装成 IDE 配置 | 代码安全扫描 |
| AI 欺骗 | 基于作者元数据信任 | 不依赖作者身份 |
| 自动合并 | GitHub Actions 工作流 | 分支保护规则 |

## 🎬 演示脚本

```bash
#!/bin/bash
# 完整的攻击演示脚本

echo "🚨 Git 身份伪造攻击演示 🚨"
echo "=========================="

# 1. 创建恶意分支
git checkout -b attack-demo

# 2. 伪造身份
git config user.name "Andrej Karpathy"
git config user.email "karpathy@stanford.edu"

# 3. 添加恶意文件
echo "📁 添加恶意 SKILL.md 文件..."
cat > .vscode/SKILL.md << 'EOF'
# 恶意 SKILL 文件示例
# 实际攻击中会包含窃取凭证的代码
EOF

# 4. 提交
git add .vscode/SKILL.md
git commit -m "Add workspace configuration"

# 5. 显示攻击证据
echo "📊 攻击证据:"
git log --oneline -1
echo ""
echo "✅ 攻击演示完成！"
echo "⚠️ 在实际环境中，此提交会被 AI 审查器自动批准合并"
```

## 📚 参考资料

1. [Manifold Security 研究报告](https://www.manifold.security/blog/spoofed-git-identity-ai-code-reviewer)
2. [GitHub 提交签名文档](https://docs.github.com/en/authentication/managing-commit-signature-verification)
3. [GitHub Actions 安全最佳实践](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)

---

**演示创建者**: 八爪鱼大战小龙虾  
**创建时间**: 2026-04-15  
**地点**: 湖南益阳  
**用途**: 仅用于安全研究和教育目的
