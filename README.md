# Crewix

**可自架的多 Agent 系統，一次運行多個 AI 助理。**

Crewix 是一套部署在自有主機（Linux／Ubuntu VM）上的多 Agent 協調架構：一個 supervisor 加最多三個 crew agent，每個 agent 擁有五個本地埠（訊息、確認、應用、排程、監控）；所有資料留在自己的機器，不經第三方雲端。適合以本地 LLM（DeepSeek 等）自架個人助理、自動化工作流程及跨機器協作的用戶。

[下載](#下載) · [安裝](#安裝) · [架構設計](#架構設計) · [授權](#授權)

---

## 重點

- **自架自持**：整套系統運行於自己的機器，資料不外流，支援本地 LLM API。
- **多 Agent 協調**：一個 supervisor 加最多 3 個 crew agent；跨機器可使用 A2A 通訊協定。
- **三層記憶**：對話流、蒸餾、中期記憶，並可配合 Brainix 擴展至五層。
- **多渠道接入**：可接入 Telegram、企業微信、微信等渠道。
- **單機一鍵安裝**：ISO 全新安裝，或使用 `.run` 套件原地升級。

## 架構設計

![Crewix 架構](docs/architecture.svg)

```
        ┌─────────────────────────┐
        │        supervisor       │   協調／排程／監控
        └───────────┬─────────────┘
        ┌────────────┼─────────────┐
   ┌────┴───┐  ┌─────┴───┐  ┌──────┴────┐
   │ agent A│  │ agent B │  │ agent C   │   最多 3 個
   └────────┘  └─────────┘  └───────────┘
   每個 agent：5 個本地埠（msg / ack / app / sched / watch）
```

跨機器協作使用 A2A（Agent-to-Agent）協定；每個 agent 綁定一個通訊頻道及一個 LLM provider。

## 下載

| 項目 | 來源 | 大小 | SHA256 |
|---|---|---|---|
| 完整安裝 ISO | https://downloads.crewix.dev/crewix-installer-1.0.0-rc319.iso | 3,584,067,584 B | `1a19080ce0b6b424e785e5430463926651483280aa8e04c1293a6a31d23c7228` |
| 升級／精簡 `.run` | [GitHub Release v1.0.0-rc319](https://github.com/wfong1399/crewix/releases/download/v1.0.0-rc319/crewix-upgrade-1.0.0-rc319.run) | 10,521,741 B | `520b7251d0caf47fdbe8e4f8a37a328b04e6bef03f49ff1953be22cab4c084fc` |
| 總校驗和 | https://downloads.crewix.dev/SHA256SUMS | — | — |

```bash
# 安裝前先校驗
sha256sum -c SHA256SUMS
```

ISO 超過 2 GB，存放於 R2 下載鏡像（downloads.crewix.dev）；GitHub 則提供較小的 `.run` 套件及校驗和。

## 安裝

**ISO（建議全新機器）：**

1. 以 ISO 開機，開啟設置精靈 `http://<host-ip>:8080/`
2. 第一頁：OS 設定，設定 root 密碼、SSH 開關，儲存並確認
3. 第二頁：Crewix 設定，輸入你的名字及 Dashboard 密碼
4. 第三頁：Agent 設定，建立第一個 agent（必須為 `supervisor`），設定名稱、角色、LLM provider 及頻道
5. 等待安裝完成，開啟 Dashboard `http://<host-ip>:24080/`
6. 使用 **+ New Agent** 新增 agent（Free 版最多 3 個 crew agent）；每個 Telegram agent 需使用自己的 bot token

**系統需求：** Linux／Ubuntu VM，建議 4 CPU／4 GB RAM；需要連網（LLM API 及訊息渠道）；一個 OpenAI 相容的模型 API key。

首次與 supervisor 對話時，supervisor 會詢問是否安裝可選能力：OCR、STT（語音轉文字）、TTS（文字轉語音）。

## 授權

本專案採用 **Apache License 2.0**，全文見 [LICENSE](LICENSE)。Crewix Free 為單機版：一個 supervisor 加最多三個 crew agent；多機／Pro 功能請聯絡 Crewix。

## 連結

- 下載首頁：https://downloads.crewix.dev/index.html
- GitHub Releases：https://github.com/wfong1399/crewix/releases
- 產品查詢：Crewix
