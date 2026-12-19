# 作品仓库索引

> 四个作品，边学边建。**骨架已创建于 D:/git-double/portfolio/**，每个都要有：架构图、README、Dockerfile、demo 录屏、量化数据。

## A. iot-ai-service（W2–W4）

| 项目 | 内容 |
|---|---|
| 状态 | ☑ 骨架已建（2026-12-20） |
| 本地路径 | D:/git-double/portfolio/iot-ai-service |
| Gogs 地址 | 待建 |
| 技术栈 | Spring Boot 3 + Spring AI / LangChain4j + PGVector + Redis + Resilience4j + SSE |
| 功能 | 多租户 RAG 知识库、告警摘要、Function Calling 查设备、MCP 工具、成本/限流/评测 |
| 量化指标 | 评测准确率 ≥85%、P95 延迟、token 成本降幅、越权次数 0 |
| 标价参考 | ¥3,000–10,000 |
| 验收 | 20 条评测问答跑通，租户隔离验证通过 |

## B. edge-ai-gateway（W6–W10）

| 项目 | 内容 |
|---|---|
| 状态 | ☑ 骨架已建（2026-12-20） |
| 本地路径 | D:/git-double/portfolio/edge-ai-gateway |
| Gogs 地址 | 待建 |
| 技术栈 | Java 17 + EMQX + TDengine + Docker + K3s + ONNX Runtime + Frigate（参考）+ ThingsBoard Edge |
| 功能 | 多协议接入、本地规则引擎、边缘视觉推理、弱网续传、配置/模型下发、可观测 |
| 量化指标 | 断网自治时长、推理帧率、带宽节省、恢复后数据完整率 |
| 标价参考 | ¥15,000–50,000 |
| 验收 | 断网 5 分钟仍能本地告警，恢复后数据不丢不重 |

## C. aiot-platform（W11–W15）

| 项目 | 内容 |
|---|---|
| 状态 | ☑ 骨架已建（2026-12-20） |
| 本地路径 | D:/git-double/portfolio/aiot-platform |
| Gogs 地址 | 待建 |
| 技术栈 | Spring Boot 微服务 + Kafka + TDengine + iot-dc3 架构 + LangGraph4j + MCP Java SDK |
| 功能 | 设备/资产管理、规则链、时序数据、Agent 巡检工作流、MCP 工具网关、配额/计费、私有化部署 |
| 量化指标 | 接入设备数、Agent 任务成功率、告警降噪比、部署耗时 |
| 标价参考 | ¥30,000–100,000+ |
| 验收 | 陌生客户能按 README 自行部署并提需求 |

## D. esp32-telemetry-node（副线 E）

| 项目 | 内容 |
|---|---|
| 状态 | ☑ 骨架已建（2026-12-20） |
| 本地路径 | D:/git-double/portfolio/esp32-telemetry-node |
| Gogs 地址 | 待建 |
| 技术栈 | ESP32 + C++/Arduino + FreeRTOS + MQTT |
| 功能 | 温湿度采集、多任务、设备端 MQTT、OTA、断网重连 |
| 量化指标 | 端云闭环打通、多任务无死锁、断网不丢数据 |
| 标价参考 | 作为 B/C 的设备端验证件，不单独报价 |
| 验收 | 传感器→ESP32→EMQX→网关→云全链路打通 |

---

## 仓库 README 模板（A/B/C 通用）

```markdown
# 项目名
一句话说清解决什么问题。

## 架构图
（放 Mermaid 或图片）

## 快速开始
docker compose up -d
一条命令跑通。

## 功能清单
- [x] 已实现
- [ ] 待实现

## 基准测试
表格：指标 / 数值 / 测试条件

## 踩过的坑
3 条，写清现象、原因、解决。

## 商业交付
可提供定制部署，联系 xxx。
```
