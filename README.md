# NTFS Pilot — 支持站点

App Store Connect 要求的两个必填 URL 由这个目录提供：

| 字段 | URL |
|---|---|
| 支持 URL | `https://jackpolaris.github.io/ntfs-pilot/` |
| 隐私政策 URL | `https://jackpolaris.github.io/ntfs-pilot/privacy.html` |

## 为什么单独一个目录

页面必须**在线可访问**（审核员会打开它），但项目源码仓库不该被
GitHub Pages 接管。所以页面在这里受版本控制，发布时只把本目录
推到独立的 `ntfs-pilot` 站点仓库——`Scripts/deploy-site.sh` 做这件事。

## 内容约束（改文案前先读）

这两页是**对外承诺**，不是宣传材料。写进去的每一句都要能被代码验证：

- 「不收集数据」的依据是 `com.apple.security.app-sandbox` 且**没有**
  `com.apple.security.network.client`——不要因为「反正没人查」就写松。
- 「脏卷拒绝挂载」的依据是 `NTFSEngine.init` 对 `is_dirty` 的处理。
- 「不缓存写入」的依据是 `NTFSVolume.synchronize` 的注释与实现。
- **不要写「写后校验」**：截至 1.0 没有实现（README 与商业方案里
  把它列为 v1 目标，代码里没有）。宣称未实现的安全能力比不宣称更危险。

## 本地预览

```bash
python3 -m http.server 8080 --directory site
# → http://127.0.0.1:8080
```
