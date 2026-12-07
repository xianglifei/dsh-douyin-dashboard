# 抖音工作台 · 静态介绍页

本目录用于通过 GitHub Pages（`main` 分支 `/docs` 目录）发布 `dsh-douyin-dashboard` 的独立静态介绍页。

- 线上地址：<https://xianglifei.github.io/dsh-douyin-dashboard/>
- 纯静态实现：零构建、零外部字体、零运行时依赖。

## 本地预览

```bash
python3 -m http.server 8765 --directory docs
```

浏览器打开 <http://127.0.0.1:8765/> 即可预览。

## 发布方式

推送到 `main` 分支后，GitHub Pages 会自动从 `main` / `/docs` 重新构建并上线。
