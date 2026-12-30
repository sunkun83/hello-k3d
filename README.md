# hello-k3d

最简单的 k3d 部署练习项目：纯静态页面 + nginx。

## 目录结构

```
hello-k3d/
├── index.html                    # 静态页面（改这里的 version 验证更新）
├── Dockerfile                    # 三行，nginx:alpine + COPY
├── .dockerignore                 # 排除不该进镜像的文件
├── k8s/app.yaml                  # Deployment + Service
└── .gitea/workflows/deploy.yml  # Gitea Actions 流水线（可选）
```

## 本地验证

```bash
docker build -t hello-k3d:v1 .
docker run --rm -p 8888:80 hello-k3d:v1
# 浏览器打开 http://localhost:8888
```

## 导入 k3d 并部署

```bash
k3d image import hello-k3d:v1 -c k3d-learn
kubectl apply -f k8s/app.yaml
kubectl get pods -l app=hello-k3d
kubectl port-forward svc/hello-k3d 8080:80
# 浏览器打开 http://localhost:8080
```

## 验证更新流程

1. 改 index.html 里的 version: v1 → v2
2. 重新构建部署：

```bash
docker build -t hello-k3d:v2 .
k3d image import hello-k3d:v2 -c k3d-learn
kubectl set image deployment/hello-k3d hello-k3d=hello-k3d:v2
kubectl rollout status deployment/hello-k3d
```

## 推到 GitHub

```bash
git init
git add .
git commit -m "init: hello-k3d"
git remote add origin https://github.com/你的用户名/hello-k3d.git
git push -u origin main
```

然后在 Gitea 里「迁移外部仓库」→ 选 GitHub → 填仓库 URL → 勾选「此为镜像」。

## 注意事项

- imagePullPolicy 用 IfNotPresent（本地导入的镜像不能用 Always）
- workflow 里用 schedule 定时兜底，因为 Gitea 镜像同步不一定触发 push 事件
- 集群名 k3d-learn 按你实际的改
