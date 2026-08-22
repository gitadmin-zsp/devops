# 示例应用：demo-app（nginx 显示版本号）

用于演示 Jenkins(CI) + ArgoCD(CD) 完整流水线的最小应用。

## 目录结构

```
demo-app\
├── Dockerfile            ← 构建镜像（build arg 注入版本号）
├── Jenkinsfile           ← Jenkins 流水线（CI：构建 + 推镜像 + 更新 yaml）
└── k8s\
    └── deployment.yaml   ← ArgoCD 管理的部署清单（CD）
```

## 本地验证构建（可选，先确认 Dockerfile 能用）

```bash
docker build --build-arg VERSION=v1 -t demo-app:v1 .
docker run -d -p 8080:80 demo-app:v1
curl http://localhost:8080
# 输出：<h1>DevOps Demo App - Version: v1</h1>
```

## 版本号怎么来的

Dockerfile 里 `ARG VERSION=v1` 接收构建参数，构建时 `--build-arg VERSION=v2` 注入。
Jenkins 流水线里用构建号 `${BUILD_NUMBER}` 当版本号，所以每次构建版本号自动 +1。

---

## 推送到 GitHub

### ① 生成访问令牌（首次 push 需要）

GitHub 2021 年后**不能用登录密码 push**，要用 **Personal Access Token**：

1. GitHub → 右上角头像 → Settings
2. Developer settings → Personal access tokens → Tokens (classic) → Generate new token
3. 勾选 `repo` 权限，生成后**复制保存**（只显示一次）

### ② 推送命令

```bash
# 进入 demo-app 目录
cd demo-app

# 初始化 + 关联远程仓库
git init
git remote add origin https://github.com/gitadmin-zsp/devops.git

# 提交所有文件
git add .
git commit -m "init: demo-app CI/CD 示例"

# 推送（用户名填 GitHub 用户名，密码填上面的 Token，不是登录密码）
git branch -M main
git push -u origin main
```

### ③ 验证

push 成功后，浏览器打开 `https://github.com/gitadmin-zsp/devops`，能看到：
- `Dockerfile`
- `Jenkinsfile`
- `k8s/deployment.yaml`

> 如果不想用 Token，也可以用 SSH 方式（更省心）：生成 SSH key，公钥加到 GitHub，远程地址改成 `git@github.com:gitadmin-zsp/devops.git`。