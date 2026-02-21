# 🚀 BBR一键加速脚本 (优化版)

> 一键开启BBR网络加速，告别卡顿，适合Linux新手，支持Ubuntu/Debian/CentOS

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Shell](https://img.shields.io/badge/Shell-Bash-green)
![Platform](https://img.shields.io/badge/Platform-Linux-blue)

---

## ✨ 功能特点

- ✅ 一键安装/启用 BBR 网络加速
- ✅ 自动检测系统（Ubuntu / Debian / CentOS）
- ✅ 自动安装依赖，无需手动配置
- ✅ 支持升级内核（含重试机制）
- ✅ 自动切换阿里云镜像源，国内速度快
- ✅ 自动识别虚拟化类型（提前预警 OpenVZ）
- ✅ 支持清理旧内核释放 /boot 空间
- ✅ 附带基础网络参数优化（TCP缓冲区等）

---

## 📦 一键安装

```bash
bash <(curl -sL https://raw.githubusercontent.com/ryantryor/newbbr/main/newbbr.sh)
```

---

## 🖥️ 支持系统

| 系统 | 版本 | 状态 |
|------|------|------|
| Ubuntu | 18.04 / 20.04 / 22.04 / 24.04 | ✅ 支持 |
| Debian | 10 / 11 / 12 | ✅ 支持 |
| CentOS | 7 | ✅ 支持 |
| CentOS | 8+ | ⚠️ 不支持（官方已停服，建议换系统） |

---

## 📋 菜单说明

```
1. 安装/启用 BBR        ← 推荐首选
2. 升级内核（Ubuntu/Debian）
3. 升级内核（CentOS）
4. 清理旧内核（释放/boot空间）
5. 查看状态
6. 💡 推荐VPS/AI服务
0. 退出
```

---

## ⚠️ 注意事项

- 需要 **root 权限** 运行
- OpenVZ 虚拟化不支持 BBR（需更换 KVM 架构 VPS）
- 内核升级后需**重启**才能生效
- 建议使用 **Ubuntu 20.04+** 或 **Debian 11+**，内核已原生支持 BBR

---

## 💡 推荐云服务商

如果你还没有 VPS，以下是我长期使用并推荐的服务商：

| 服务商 | 特点 | 链接 |
|--------|------|------|
| 🖥 **RackNerd** | 高性价比美国VPS，适合建站/科学上网 | [立即购买](https://my.racknerd.com/aff.php?aff=18441) |
| 🚀 **搬瓦工 (BandwagonHost)** | 老牌稳定，CN2精品线路 | [立即购买](https://bandwagonhost.com/aff.php?aff=80854) |
| 🤖 **RunPod** | 按需GPU云服务，跑AI大模型首选 | [立即使用](https://runpod.io?ref=ut0jez4s) |
| ☁️ **阿里云** | 国内稳定云服务器，点击享10%折扣 | [立即购买](https://www.aliyun.com/minisite/goods?userCode=tdk43jyw) |
| ☁️ **腾讯云** | 国内优质云服务，新用户超低价 | [立即购买](https://curl.qcloud.com/7EQPRMGF) |
| 🎨 **哩布哩布AI** | 国内顶级AI绘画平台，注册即送积分 | [立即使用](https://www.liblib.art/viphome?referralCode=sW2nzHV5) |

---

## 📄 License

MIT License — 欢迎 Star ⭐ 和 Fork

---

> 作者: **RyanTryor** | GitHub: [@ryantryor](https://github.com/ryantryor)
