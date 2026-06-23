# 幕墙工程顾问 Codex 插件包

这是用于在另一台 Mac（例如 MacBook Air）上的 Codex 安装“幕墙工程顾问”插件的离线转移包。

## 下载

- 插件包：`curtain-wall-consultant-macbook-air.zip`
- SHA256：`ab25a51bd5e9fd821a3b1715c7a5ad96a16867cbcd7a9e8e12e79a75b4c2eb8f`

## 安装

在目标 Mac 上下载并解压后，在解压出来的 `curtain-wall-consultant-package` 目录中运行：

```bash
codex plugin marketplace add "$PWD"
codex plugin add curtain-wall-consultant@curtain-wall-air-transfer
```

安装完成后重启 Codex。

