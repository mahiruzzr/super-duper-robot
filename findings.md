# 從爆炸到雙回收：SpaceX 星艦 16 次試飛的進化分析 — 數據發現

- 範圍：Flight 1（2023-04-20）至 Flight 16（2026-12-21，飛船 2026-12-22 夾住），共 **n=16** 次整合試飛，全部自 Starbase 發射。
- 查閱日期：2026-12-24。數據檔：`starship_flights.csv` / `starship_flights.json`（同內容，JSON 含 sources）。
- 間隔定義：UTC 起飛日期相減的日曆天數；Flight 1 的 `gap_days` 為 null（CSV 空值）。
- 結局分類：`catch`＝塔臂夾住回收；`splashdown`＝受控濺落（不回收再用）；`lost`＝解體／硬撞擊／飛行終止等非受控結局。括號內為中文說明。

## 關鍵發現

### 1. 發射間隔：中位數 66 天，長尾來自兩次大停頓
- 15 個間隔（天）：212, 117, 84, 129, 37, 58, 49, 82, 91, 48, **221**, 63, 66, 46, 38。
- **中位數 66 天**（與 Sillectus tracker 公布值一致）、**最短 37 天**（Flight 5→6，2024-10-13→11-19）、**最長 221 天**（Flight 11→12，2025-10-13→2026-05-22，V2→V3 與 Pad 1→Pad 2 換代）、平均 89.4 天（被長尾拉高，故報告應以中位數為主）。
- 第二長 212 天是 Flight 1→2（首飛爆炸後修台與調查）。扣除這兩次 >200 天的停頓，其餘 13 個間隔都在 37–129 天。
- 趨勢（描述性）：V3 時期（Flight 12→16 的 4 個間隔：63, 66, 46, 38）中位數 54.5 天、且逐次縮短；但 n 太小且含換代效應，不能宣稱顯著加速（見限制）。

### 2. 回收進化時間軸：助推器先學會回家，飛船晚了 13 個月
| 里程碑 | Flight | 日期 |
|---|---|---|
| 兩級首次受控濺落 | 4 | 2024-06-06 |
| 首次夾助推器（B12） | 5 | 2024-10-13 |
| 首次重飛助推器（B14-2） | 9 | 2025-05-27 |
| 首次進軌道＋在軌部署 26 顆 Starlink V3 | 14 | 2026-09-28 |
| 首次夾飛船（S42，次日夾住） | 15 | 2026-11-13 起飛／11-14 夾住 |
| 首次雙回收（B23＋S43） | 16 | 2026-12-21 起飛／12-22 夾飛船 |

- 全期 tally：助推器 catch 4（Flight 5, 7, 8, 16）、受控 splashdown 5（4, 6, 10, 11, 14）、lost 7；飛船 catch 2（15, 16）、splashdown 8（4, 5, 6, 10, 11, 12, 13, 14）、lost 6。
- 助推器夾取嘗試共 6 次（Flight 5, 6, 7, 8, 15, 16），成功 4 次；失敗的兩次（6 塔台檢查取消、15 燃料質量低取消）都改道離岸，沒有撞塔。飛船夾取嘗試 2 次、成功 2 次。
- 注意：夾住 ≠ 已重飛。截至 Flight 16，只有助推器重飛過（B14、B15 各 2 次）；尚無飛船重飛紀錄（多來源一致）。

### 3. 版本對比 V1 / V2 / V3（以飛船世代計）
| 版本 | Flights | 次數 | 助推器 catch/splash/lost | 飛船 catch/splash/lost | 特徵 |
|---|---|---|---|---|---|
| V1 | 1–6 | 6 | 1 / 2 / 3 | 0 / 3 / 3 | 從未分離→熱分離→雙濺落→首次夾助推器 |
| V2 | 7–11 | 5 | 2 / 2 / 1 | 0 / 2 / 3 | 飛船連續 3 次損失（7, 8 上升、9 姿態），10–11 才恢復並首度部署模擬器 |
| V3 | 12–16 | 5 | 1 / 1 / 3 | 2 / 3 / 0 | 飛船 5/5 受控結局、進軌道、雙回收；但助推器前 4 次僅 1 次受控濺落 |

- V2 時期助推器仍是 V1 世代（Flight 11 明確為「最後 V2 飛船＋最後 V1 助推器」），V3 起兩級與 Raptor 3、Pad 2 同步換代——版本效應與發射台／引擎效應無法分離。
- 最值得寫進報告的反差：V3 飛船可靠性跳升（0 損失），但 V3 助推器回收反而倒退（12, 13 硬濺落、15 取消夾取），直到 Flight 16 才首次夾住 V3 助推器。

### 4. 失敗階段分布：失敗點一路往後移
以「該次最主要的非受控結局階段」粗分（詳見 CSV `failure_stage`，多階段失敗會並列）：
- 上升／分離：Flight 1（未分離）、2（分離後兩級皆失）、7、8（飛船上升損失）。
- 重返／滑行姿態：Flight 3（飛船重返）、9（飛船姿態失控）。
- 著陸／返推：Flight 3、9、12、13、15 的助推器（著陸燃燒或返推問題）。
- 無非受控結局（兩級皆 catch 或受控 splashdown）：Flight 4, 5, 6, 10, 11, 14, 16，共 7/16；且 Flight 10 之後 7 次中只有 12, 13, 15 的助推器是非受控結局，飛船自 Flight 10 起 7/7 受控。
- 解讀：早期失敗在「飛不上去／分不開」，中期在「飛船上升與姿態」，後期只剩「助推器精準回收」——失敗階段後移本身就是進化證據。

### 5. Starlink 部署量：從模擬器到入軌真衛星
| Flight | 部署數 | 類型 |
|---|---|---|
| 9 | 0（攜帶 8，艙門未開） | 模擬器未部署 |
| 10 | 8 | 模擬器（次軌道燒毀） |
| 11 | 8 | 模擬器 |
| 12 | 22 | 20 模擬器＋2 改裝 Starlink 影像衛星（次軌道） |
| 13 | 20 | 真 Starlink V3（次軌道，約 20 分鐘後燒毀） |
| 14 | 26 | 真 Starlink V3（**入軌**） |
| 15 | 26 | 真 Starlink V3（入軌） |
| 16 | 24 | 真 Starlink V3（入軌） |

- 合計部署物件 134 件；其中真 Starlink V3 共 96 顆（Flight 13–16），真正入軌 76 顆（Flight 14–16：26+26+24）。模擬器 36 具（8+8+20），另有 2 具改裝影像衛星不計入真 V3。
- Flight 16 由 26 減為 24 顆，部分來源歸因於保留更多助推器推進劑（回應 Flight 15 燃料不足取消夾取）——此因果說法來自媒體轉述，標記為未經 SpaceX 官方頁直接證實。

## 限制（報告必須明寫）
- **n=16，只能做描述性分析**：樣本太小、每次試飛目標與硬體都不同（非重複實驗）、版本／發射台／引擎同時換代，任何「成功率」「加速趨勢」都不能做推論統計或因果宣稱；百分比只能當描述（如 4/6 夾取成功），不可外推未來可靠度。
- 結局分類是本數據集的編碼選擇（catch/splashdown/lost 三分），與 SpaceX 官方「mission success」框架不同：例如 Flight 12 官方任務多項目標達成，但助推器在此編為 lost。
- 日期為 UTC 起飛日；Flight 15/16 飛船夾取在起飛次日，間隔計算不含回收日。

## 來源清單（查閱 2026-12-24，至少兩獨立來源交叉）
1. Sillectus Starship Flight Tracker — https://sillectus.com/lab/starship-flight-tracker/ （逐列編號/版本/發射台/結局；last updated 2026-12-22；每列引 SpaceX＋NASASpaceflight 等）
2. AerospaceQuant（彙整 Launch Library 2，交叉 CBS/CNBC）— https://aerospacequant.com/news/starship-has-caught-3-boosters-and-1-ship-in-15-flights-before-flight-16/ （含 Flight 16 於 2026-12-22 的更新）
3. The Space Road — https://thespaceroad.com/articles/every-starship-flight-so-far/ （SpaceX 任務頁彙整，updated 2026-12-23）
4. TeslaNorth Starship Flight Tracker — https://teslanorth.com/spacex-starship-flight-tracker/ （輔助核對；搜尋摘要顯示 last updated 2026-12-13，僅涵蓋至 Flight 15）
5. Visit Starbase flights — https://visit-starbase.com/flights （輔助核對編號/版本/結局）
6. Flight 12 載荷細節另核：SpaceX Flight 12 任務頁轉載與 Starship Desk（20 模擬器＋2 改裝衛星）；Flight 10/11 模擬器 8 具另核 Space.com／TeslaNorth 摘要。

錨點核對結果：Flight 5（2024-10-13）首次夾助推器 ✓；Flight 14（2026-09-28）首次進軌道部署 26 顆 ✓；Flight 15（2026-11-13）首次夾飛船 ✓；Flight 16（2026-12-21）首次雙回收、部署 24 顆 ✓；間隔中位數 66 天 ✓（自行以日期重算一致）。

## 來源衝突與採用理由
1. **Flight 15 助推器結局**：Sillectus 編 `Lost`（飛行終止於著陸燃燒結束）；The Space Road／Visit Starbase 簡稱「splashdown／夾取取消後濺落」；AerospaceQuant 引 CBS/CNBC 稱其在觸水前爆炸。採用 `lost`，因有飛行終止／爆炸證據，非受控軟濺落；CSV notes 已註明。
2. **Flight 12/13 助推器**：Sillectus 編 `Lost`；The Space Road 稱「hard splashdown」。採用 `lost（硬濺落）` 並保留「硬濺落」字樣，兩種說法都呈現。
3. **Flight 14 飛船濺落點與軌道時長**：Sillectus 稱夏威夷以北、約 3 小時；The Space Road 稱北太平洋、約 3 小時 10 分、提前結束；TeslaNorth 摘要稱「智利以西太平洋、約 6 圈 9 小時 50 分」（疑為原計畫值）；另有來源稱約 2 圈。採用「北太平洋、約 3 小時、提前結束」，圈數不寫死；9 小時 50 分視為計畫而非實際。
4. **Flight 14 助推器濺落后刻意觸發飛行終止**：Sillectus 明言此舉仍計 splashdown；本數據集採同一規則（受控濺落後刻意銷毀 ≠ lost），與 Flight 15 的「取消夾取後飛行終止」區別在於前者已完成受控濺落。
5. **飛船 splashdown 總數**：Sillectus 稱 8 次受控目標濺落＋2 次夾取；Visit Starbase 稱 10 次 ship splashdowns。差異在計數口徑（是否把夾取或濺落后爆炸的 Flight 12 等計入）。本數據集逐列編碼為 splashdown 8、catch 2、lost 6，總數可由 CSV 重算。
6. **Flight 7 是否攜帶模擬器**：一來源稱 S33 攜帶 10 具模擬器；Starship Desk 稱官方頁無載荷紀錄。部署數確定為 0（飛船上升段損失）；「攜帶 10 具」標記未驗證，不寫入部署量。
7. **Flight 16 衛星 24 顆的原因**：媒體歸因保留推進劑；未見 SpaceX 官方直接證實，標記為轉述說法。
8. **版本標籤**：各來源以 V1/V2/V3 標整體飛行，但 Flight 7–11 助推器實為 V1 世代。CSV `version` 以飛船世代為準，findings 已註明，避免誤讀為兩級同步換代（V3 除外）。
