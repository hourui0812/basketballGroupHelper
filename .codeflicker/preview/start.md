# 篮球分队助手 启动指南

## 项目概述
这是一个纯静态 HTML 项目（单文件 index.html），无需构建或安装依赖，直接用本地 HTTP 服务器或浏览器打开即可使用。

## . - basketball-group-helper

### 快速启动

**方式一：Python HTTP 服务器（推荐）**

```bash
cd /Users/hourui05/hourui-kuaishou-web/basketball-group-helper
python3 -m http.server 8080
```

**启动后访问**：http://localhost:8080

**方式二：直接用浏览器打开**

```bash
open index.html
```

```yaml
subProjectPath: .
command: python3 -m http.server 8080
cwd: .
port: 8080
previewUrl: http://localhost:8080
description: 篮球分队助手，纯静态 HTML 单文件项目，通过本地 HTTP 服务器预览
```
