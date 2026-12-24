# AIRAN 入门指南

想跑一次 5G 仿真，先选 **OAI 软件路线**。想看香山如何连接 DDR 和 B210，选 **FPGA 硬件路线**。两条路线独立，第一步都不需要接天线。

| 手头的设备 | 从哪里开始 | 第一次验收看什么 |
|---|---|---|
| x86 Linux、ARM64 或 K3 | [OAI 从零复现](tutorials/reproduction/README.md) | gNB 监听、软件 UE 同步、两端计数增长 |
| 只有普通电脑，想研究香山 | [XSAI-UVHS2 双核快照](https://github.com/brownjudy797-glitch/XSAI-UVHS2) | 离线脚本输出 `DUAL_RC_SNAPSHOT_PASS` |
| 已部署 K3 和实验核心网 | [核心网指南](tutorials/k3-cn5g/README.md) · [真实 UE 接入](tutorials/quickstart/README.md) | 分别确认注册、PDU 会话、双向 IP 收发 |

## 先跑软件仿真

在 Linux 终端克隆已验收的 K3 版本。这个标签固定了源码和依赖说明，方便复现时比较差异。

```bash
git clone --branch k3-acceptance-20261030-r1 https://github.com/brownjudy797-glitch/XSAI_AIRAN.git "$HOME/XSAI_AIRAN-repro"
cd "$HOME/XSAI_AIRAN-repro"
git rev-parse --short=12 HEAD
```

提交号应为 `58194a54ce34`。按[复现教程第 2–5 节](tutorials/reproduction/README.md)安装依赖、准备源码、构建并运行一次 `--smoke`。按本机在线 CPU 选择核号。进程退出码为 0，且本轮 `metadata.json` 中的 `status` 为 `passed`，才算通过。

- 查性能瓶颈时，按平台选 [x86](tutorials/x86-rfsim/README.md)、[ARM64](tutorials/arm64-rfsim/README.md) 或 [K3 RV64](tutorials/k3-rv64/README.md)。
- [K3 验收记录](benchmarks/results/k3-20261030/README.md)包含短时吞吐和丢包数据。K3 曾在停机时发生 UPF 异常，长时间稳定性仍需复测。请勿把这些数据当成香山 FPGA 的结果。

## 再看香山 FPGA

[双核工程首页](https://github.com/brownjudy797-glitch/XSAI-UVHS2)提供双核离线验证、RTL 阅读顺序和恢复条件。[四核 F0/F3 分支](https://github.com/brownjudy797-glitch/XSAI-UVHS2/tree/codex/quad-xsai-coherent)收录了设备树、OAI 补丁和离线测试，完整位流与运行数据库未上传。

## 复现遇到问题时

请记录平台、提交号、执行命令、首条错误和对应日志片段。去掉密码、密钥、SIM 鉴权参数和设备序列号。真实空口测试另需实验室授权和设备排期。
