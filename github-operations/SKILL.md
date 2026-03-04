# GitHub Operations

## Overview

GitHub操作指南，包含仓库创建、代码推送、Token管理、API调用等常用操作。

## When to Use

- 创建GitHub仓库
- 推送代码到GitHub
- 配置Git远程仓库
- 使用GitHub API进行自动化操作
- 管理Personal Access Token

## Token Management

### Token类型选择

| 类型 | 用途 | 权限范围 |
|------|------|----------|
| Classic Token | 推荐日常使用 | repo (完整仓库访问) 或 public_repo (仅公开仓库) |
| Fine-grained Token | 精细化权限控制 | 需要单独配置仓库访问权限 |

### 创建Classic Token步骤

1. 访问 https://github.com/settings/tokens
2. 点击 "Generate new token (classic)"
3. 填写Token名称（如：opencode-operations）
4. 勾选权限：
   - `repo` - 完整仓库访问（推荐）
   - `public_repo` - 仅公开仓库访问
5. 设置过期时间（建议90天）
6. 点击 "Generate token"
7. **立即复制保存**，Token只显示一次

### Token存储

```bash
# 创建.env文件（不被git提交）
cat > .env << 'EOF'
GITHUB_TOKEN=your_token_here
GITHUB_USERNAME=your_username
REPO_NAME=your_repo_name
EOF

# 确保.env在.gitignore中
echo ".env" >> .gitignore
```

## Repository Operations

### 创建仓库（API方式）

```bash
# 使用curl创建公开仓库
curl -s -X POST https://api.github.com/user/repos \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-repo",
    "description": "My repository description",
    "private": false
  }'
```

### 检查仓库是否存在

```bash
# 返回200表示存在，404表示不存在
curl -s -o /dev/null -w "%{http_code}" \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$USERNAME/$REPO_NAME
```

### 获取仓库信息

```bash
curl -s -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$USERNAME/$REPO_NAME
```

## Git Configuration

### 初始化仓库

```bash
git init
git config user.name "Your Name"
git config user.email "your@email.com"
```

### 添加远程仓库

```bash
# 方法1：使用Token直接认证
git remote add origin https://USERNAME:TOKEN@github.com/USERNAME/REPO.git

# 方法2：后续添加Token
git remote set-url origin https://USERNAME:TOKEN@github.com/USERNAME/REPO.git
```

### 推送代码

```bash
# 首次推送
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main

# 后续推送
git push origin main
```

## GitHub API Common Operations

### 列出用户所有仓库

```bash
curl -s -H "Authorization: token $GITHUB_TOKEN" \
  "https://api.github.com/user/repos?per_page=100"
```

### 获取仓库文件列表

```bash
curl -s -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$USERNAME/$REPO_NAME/contents/
```

### 获取文件内容

```bash
curl -s -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$USERNAME/$REPO_NAME/contents/README.md
```

### 创建文件

```bash
# 需要将内容base64编码
CONTENT=$(echo "Hello World" | base64 -w0)
curl -s -X PUT https://api.github.com/repos/$USERNAME/$REPO_NAME/contents/test.txt \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{
    \"message\": \"Add test file\",
    \"content\": \"$CONTENT\"
  }"
```

### 删除仓库

```bash
curl -s -X DELETE \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$USERNAME/$REPO_NAME
```

## Troubleshooting

### Authentication Failed

**问题**: `Authentication failed`

**解决**:
1. 确认Token有效且未过期
2. 确认Token具有repo权限
3. 确认用户名和Token拼写正确

### 443 Connection Failed

**问题**: `Failed to connect to github.com port 443`

**解决**:
1. 检查网络连接：`ping github.com`
2. 设置代理（如需要）
3. 尝试SSH方式推送

### Token权限不足

**问题**: `Resource not accessible by personal access token`

**解决**:
1. 确认使用Classic Token（非Fine-grained）
2. 确认勾选了repo权限
3. 如使用Fine-grained Token，需要在Token设置中单独配置仓库访问权限

### Push被拒绝

**问题**: `push declined due to email privacy restrictions`

**解决**:
```bash
git config user.email "your_email@users.noreply.github.com"
```

## Security Best Practices

1. **绝不提交Token**：将Token存储在.env文件中并添加到.gitignore
2. **定期轮换**：每90天更换一次Token
3. **最小权限**：只授予所需的最小权限
4. **环境隔离**：不同项目使用不同的Token
5. **立即撤销**：如发现泄露立即撤销并重新生成

## Quick Reference

```bash
# 创建仓库
curl -s -X POST https://api.github.com/user/repos \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"repo-name","private":false}'

# 检查仓库状态
curl -s -o /dev/null -w "%{http_code}" \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$USER/$REPO

# 验证Token
curl -s -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user
```

## Environment Variables

项目中常用的环境变量：

| 变量名 | 说明 | 示例 |
|--------|------|------|
| GITHUB_TOKEN | Personal Access Token | ghp_xxxx |
| GITHUB_USERNAME | GitHub用户名 | happydong |
| REPO_NAME | 仓库名称 | my-project |
| REPO_DESCRIPTION | 仓库描述 | My Project |
| REPO_VISIBILITY | 可见性 | public/private |
