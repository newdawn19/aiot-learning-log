# AIoT Learning Log

> Java 后端 → 端边云全栈 AIoT 工程师的公开学习日志。
> 记录 24 周 / 144 课时（+ 嵌入式副线 12 课时）的转型过程：踩坑、基准测试、架构图、可交付作品。
> 技术栈：Java 为主，Python 做工具链，C/C++ 做设备端补位。

[![Gogs](https://img.shields.io/badge/repo-gogs-orange.svg)](http://192.168.167.28:3000/qg-server/aiot-learning-log)

---

## 一、定位

**做「端边云全栈 AIoT 工程师」**——把设备接进来、把模型跑在边缘、把 AI 能力封装成业务系统能调用的服务。

技术路线是 T 型：横向 Java 后端 / Python 工具链 / AI 工程化 / 云端平台，纵向嵌入式 C/C++ 补位（**够用、能落地、能和硬件工程师对话**，不做十年固件深度）。

已有基础：Java/Spring Boot、Netty/MQTT 集群、设备接入与授权、多租户、云存储配额、会员生命周期。
待补缺口：边缘 AI 部署（ONNX/TensorRT）、AI 应用层（RAG/Agent/MCP）、IoT 平台二开、**设备端 C/C++（ESP32/FreeRTOS）**。

> 详细战略定位与嵌入式副线课时见 [position.md](position.md)。

## 二、24 周路线图

| 阶段 | 周次 | 课时 | 核心内容 | 产出 |
|---|---|---|---|---|
| 0 地基 | W1 | 6 | 定位、环境、MQTT 热身 | 本仓库 + 一键环境 |
| 1 AI 工程化 | W2–5 | 24 | Spring AI、RAG、MCP、Agent | `iot-ai-service` + 第一笔兼职 |
| 2 边缘 AI | W6–10 | 30 | EMQX、ThingsBoard、K3s、ONNX、Frigate | `edge-ai-gateway` |
| 3 平台化 | W11–15 | 30 | iot-dc3、Agent 工作流、多租户 SaaS | `aiot-platform` |
| 4 变现 | W16–20 | 30 | 个人品牌、报价、合同、高价单 | 客户案例 + 开源影响力 |
| 5 转型 | W21–24 | 24 | 简历、面试、内部转岗、谈薪 | 目标岗位 offer |
| 副线 E | 穿插 W1/W6–10 | 12 | ESP32、C++ 速补、FreeRTOS、设备端 MQTT、OTA | `esp32-telemetry-node` |

每个课时的详细编排见 [AIoT转型作战计划-24周144课时.md](../WorkBuddy/2026-12-04-10-22-23/AIoT转型作战计划-24周144课时.md)（本地文档）。嵌入式副线详见 [notes/embedded-cpp-roadmap.md](notes/embedded-cpp-roadmap.md)。

## 三、作品仓库（边学边建）

| 仓库 | 状态 | 技术栈 | 目标 |
|---|---|---|---|
| `iot-ai-service` | 待建（W2 开始） | Spring AI + PGVector + Redis + MCP | 多租户设备智能助手 |
| `edge-ai-gateway` | 待建（W6 开始） | EMQX + TDengine + K3s + ONNX | 端边云协同网关 |
| `aiot-platform` | 待建（W11 开始） | iot-dc3 架构 + LangGraph4j + MCP SDK | 多租户 AIoT SaaS |
| `esp32-telemetry-node` | 待建（副线 E） | ESP32 + C++/Arduino + FreeRTOS + MQTT | 设备端验证件，打通端云闭环 |
| 本仓库 | 进行中 | Markdown + Docker Compose | 公开学习日志 |

进展详见 [projects/README.md](projects/README.md)。

## 四、周复盘

- [2026-W49](weekly/2026-W49.md) — 阶段 0，建仓库与环境（当前）
- 模板：[weekly/_TEMPLATE.md](weekly/_TEMPLATE.md)

## 五、技术笔记

- [MQTT 协议要点](notes/mqtt-protocol.md) — QoS / retained / LWT / 主题规范（W3 填充）
- [嵌入式 C/C++ 副线路线](notes/embedded-cpp-roadmap.md) — 12 课时，从 ESP32 点灯到 OTA
- 更多笔记见 [notes/](notes/)

## 六、文章

（待发布。每两周至少一篇，发布后在此登记标题与链接。）

## 七、本地环境复现

```bash
cd docker
docker compose up -d
```

启动后：

- EMQX Dashboard: http://localhost:18083（默认 admin/public，首次登录改密码）
- MQTT TCP: `mqtt://localhost:1883`
- TDengine REST: http://localhost:6041
- MySQL: localhost:13306（root/aiot_root_2026，仅本地学习用）
- Redis: localhost:6379

> 密码仅用于本地学习环境，不要照搬至公网或生产。

## 八、联系

- Gogs: http://192.168.167.28:3000/qg-server/aiot-learning-log
- 欢迎提 issue 交流 AIoT / 边缘 AI / 兼职交付经验。
