# 影飞 YingPlay 更新分发仓库

这个仓库**只放安装包和更新元数据**，不包含应用源码。

## 为什么单独一个仓库

应用内的版本更新由 GitHub Release 驱动，客户端按固定入口读取：

```
https://github.com/jiangjun-wangu/yingplay_update_apk/releases/latest/download/updates.json
```

源码仓库是私有的，而 GitHub 加速器只做**匿名转发**——对私有仓库的 Release 资产
GitHub 会返回 404（而不是 403，以避免泄露仓库是否存在）。因此安装包必须挂在一个
**公开**仓库上，才能被加速器取到。

## 目录约定

每次发版是一个 Release，`tag` 用 `v<版本号>`，资产固定三件：

| 资产 | 说明 |
|------|------|
| `YingPlay-<版本>-android-tv.apk` | 电视端安装包 |
| `YingPlay-<版本>-android-mobile.apk` | 手机端安装包 |
| `updates.json` | 更新元数据，客户端固定入口 |

`updates.json` 里带 `sha256` 与 `size`，客户端下载后强制校验，被替换的包会直接
校验失败而拒装。加速源只做透明转发，无法篡改内容。

## 发布方式

发布动作由源码仓库的 `scripts/publish_release.py` 完成，会从签名后的 APK 里读取
版本号与摘要，避免手写元数据出错。本仓库不需要人工维护文件。

## 另一个目录：`telemetry/`

这个仓库还承担一件事——**收集由用户主动导出的崩溃报告与使用建议**，用于下一版
的需求审查。数据不参与发版，与 Release 完全解耦。

入口：[`telemetry/README.md`](telemetry/README.md)

要点：客户端**没有自动上报通道**，所有诊断数据只存在用户设备本机，必须由用户自己
导出后经维护者手工归档。目录内附有两份 JSON Schema，字段与客户端实现严格对应，
以及一份需求审查记录模板。