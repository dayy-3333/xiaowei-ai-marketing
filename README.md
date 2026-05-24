# 小微商家AI营销助手

为小微商家提供一键生成全套营销物料的AI工具——朋友圈文案、推广标题、海报描述、口播脚本，30秒搞定。

## 技术栈

- **后端**: Python Flask
- **前端**: 原生 HTML / CSS / JavaScript（移动端优先）
- **部署**: Render.com (gunicorn)
- **AI**: 预留大模型 API 接口（当前使用内置模板库兜底）

## 本地运行

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 启动服务
python app.py

# 3. 浏览器打开
# http://127.0.0.1:5000
```

## 部署到 Render.com

1. 将项目推送到 GitHub 仓库
2. 在 Render 控制台选择 "New Web Service"
3. 关联 GitHub 仓库，Render 会自动读取 `render.yaml` 配置
4. 点击部署，等待构建完成即可

或使用命令行（render-cli）：

```bash
render deploy
```

## 项目结构

```
output/
  app.py              # Flask 后端（路由 + 模板库）
  templates/
    index.html        # 单页前端（首页 + 历史 + 模板 + 我的）
  requirements.txt    # Python 依赖
  render.yaml         # Render 部署配置
  Procfile            # 备用启动配置
  runtime.txt         # Python 版本锁
  .gitignore          # Git 忽略规则
```