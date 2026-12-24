# 從爆炸到雙回收：SpaceX 星艦 16 次試飛的進化分析

資料科學期末報告

- 系級：資工三
- 姓名：張政榮
- 學號：111310546

## 內容說明

本 repo 收錄 SpaceX 星艦（Starship）全部 16 次整合試飛（Flight 1，2023-04-20 至 Flight 16，2026-12-21）的結構化數據、分析發現與互動 dashboard。

| 檔案 | 說明 |
|---|---|
| `index.html` | 互動 dashboard（單一 HTML、離線可開）：KPI、16 次試飛時間軸、發射間隔圖、V1/V2/V3 版本對比、回收里程碑、失敗模式、Starlink 部署、完整數據表 |
| `starship_flights.csv` | 16 次試飛數據（日期、助推器/飛船編號、版本、發射台、兩級結局、里程碑、間隔天數、失敗階段、Starlink 部署） |
| `starship_flights.json` | 同上 JSON 版，含來源清單 |
| `findings.md` | 分析發現、來源衝突註記與限制 |

簡報與 dashboard 線上版：

- Canva 簡報：https://canva.link/9g5uzmxzveazpe8
- Muse Space dashboard：https://muse.ai/s/xing-jian-16-ci-shi-fei-jin-hua-fen-xi-fxj75ax00xtxjx0xp/lggxakE4c2NYwSrjK0Eq-5EbWs8iViZCAByPcMJG8Gs

## 關鍵發現

1. **發射間隔中位數 66 天**，最短 37 天（Flight 5→6）、最長 221 天（Flight 11→12，V2→V3 換代）。V3 時期最後兩個間隔較短（46、38 天），但 n 太小，不下趨勢結論。
2. **回收進化**：助推器被塔臂夾住 4 次（Flight 5, 7, 8, 16）、飛船 2 次（Flight 15, 16）；Flight 16 首次雙回收。飛船夾取 2 次全成功，但尚無飛船重飛紀錄。
3. **版本反差**：V3 飛船 5/5 受控結局、進軌道、雙回收；但 V3 助推器前 4 次僅 1 次受控濺落，直到 Flight 16 才首次夾住。V2 飛船曾連失 3 次（Flight 7, 8, 9）。
4. **失敗點後移**：早期死在上升/分離，中期是飛船重返與姿態，後期只剩助推器著陸/返推；Flight 10 起飛船 7/7 受控，兩級皆受控共 7/16 次。
5. **Starlink 部署**：真 Starlink V3 共部署 96 顆（Flight 13–16），其中真正入軌 76 顆（Flight 14–16：26+26+24）；另有模擬器 36 具。

## 資料來源

至少兩個獨立來源交叉核對（查閱日期 2026-12-24），來源衝突處已在 `findings.md` 註明並保留兩種說法：

- Sillectus Starship Flight Tracker：https://sillectus.com/lab/starship-flight-tracker/
- The Space Road：https://thespaceroad.com/articles/every-starship-flight-so-far/
- AerospaceQuant（Launch Library 2 彙整）：https://aerospacequant.com/news/starship-has-caught-3-boosters-and-1-ship-in-15-flights-before-flight-16/
- TeslaNorth Starship Flight Tracker：https://teslanorth.com/spacex-starship-flight-tracker/
- Visit Starbase：https://visit-starbase.com/flights

## 限制

n=16 只能做描述性分析（時間軸、中位數、計數對比），不能做推論統計或因果結論。版本效應與發射台、引擎換代同時發生，無法分離各自影響。
