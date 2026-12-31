# 土地公爺爺的一天

吳又又、林耘安｜國立陽明交通大學 應用藝術研究所 碩一甲組｜「虛幻實境」期末作品，2026 年 12 月

一件用 Unreal Engine 與 3D Gaussian Splatting 做的第一人稱敘事作品。觀眾坐上交大光明福德宮的神座，用土地公的眼睛往廟門外看，經歷從早晨到傍晚的一天。

> 平常我們是提出願望的人。這一次，換你聆聽願望。

<img src="img/w-101.jpg" width="100%" alt="土地公視角：螺鈿神域與廟門外的布袋戲">

完整的作品檔案（線上版）：<https://anniebelly.github.io/a-day-as-tudigong/>

<br>

## 現況

| 項目 | 狀態 |
|---|---|
| 作品 | 已完成，成果影片約 12 分鐘 |
| 這個 repo | 作品檔案：現場、掃描過程、成果截圖、60 秒精華影片 |
| 線上版 | <https://anniebelly.github.io/a-day-as-tudigong/> |
| 不在這裡的 | Unreal 專案檔、掃描資料（每份約 600 MB）、完整影片與音軌 |
| 最後更新 | 2026-12-31 |

<br>

## 作品在做什麼

1. **上午**：在神座上醒來，零星信眾來拜
2. **看戲**：宣奇劇坊在廟門外演布袋戲（伴仙儀式、主戲《大破桃花源》）；看到精彩處，神域會像心跳一樣脈動
3. **中午**：很多人的願望同時湧進來
4. **午後**：土地公決定回應，金光照進廟裡；一個找不到車位的女孩來求助
5. **夕陽**：女孩停好車回來道謝，還願的人潮出現
6. **傍晚**：人聲退去，土地公回座

<img src="img/w-20a.jpg" width="100%" alt="五個時段的光線：上午、中午、午後、夕陽、傍晚">

<br>

## Before：現場

福德宮就在校門口，廟門正對馬路。我們先到現場，站在神龕的位置往外看。

| | |
|---|---|
| <img src="img/before-altar.jpg" alt="從廟內往外看"> | <img src="img/before-shrine.jpg" alt="神龕上方"> |
| 從廟內往外看：供桌、香爐、龍柱、校門口 | 神龕上方的木雕藻井與龍形吊燈 |

<br>

## 怎麼做的

| 步驟 | 內容 |
|---|---|
| 1 現場拍攝 | 用 Insta360 全景相機在廟內與校門口街道拍攝 |
| 2 場景重建 | 訓練成 3D Gaussian Splatting（廟內與街道各約一千萬點） |
| 3 匯入 Unreal Engine | 兩份掃描對齊，觀眾位置固定在神像的眼睛 |
| 4 螺鈿 | 直接改寫每個掃描點的顏色：牆面與地板切成貝片、算出虹彩、畫上描金線；神龕與供品保留原貌 |
| 5 布袋戲 | 實拍影片去背、調色後放進場景 |
| 6 信眾與顯化 | 信眾是聚合的人影；土地公回應時出現金色光束與微塵 |

| | |
|---|---|
| <img src="img/proc-04.jpg" alt="訓練中"> | <img src="img/proc-08.jpg" alt="訓練後段"> |
| 訓練中：屋簷開始成形 | 後段：匾額與牆面清楚 |
| <img src="img/w-102.jpg" alt="廟內螺鈿"> | <img src="img/w-106.jpg" alt="廟埕螺鈿浪"> |
| 廟內：螺鈿覆蓋的範圍就是神域 | 廟埕：螺鈿像浪一樣融進柏油路 |
| <img src="img/w-40.jpg" alt="戲台調色"> | <img src="img/w-26.jpg" alt="金色顯化"> |
| 戲台：去背與調色 | 顯化：金光照進廟內 |

<br>

## 出處與致謝

**創作者**：吳又又、林耘安（共同創作）

**合作與感謝**：交大光明福德宮（拍攝場域）、宣奇劇坊（布袋戲演出，演出內容屬宣奇劇坊）、謝啟民老師

**AI 使用聲明**：製作過程使用 Claude 與 ChatGPT 協助程式撰寫與技術問題；創作概念、劇本與美術判斷由創作者決定。

**研究引用**：下列心理學研究是塑造土地公角色的參考，說明的是人的心理與行為；神明的回應屬於作品的創作設定。

- Bartlett, M. Y., & DeSteno, D. (2006). Gratitude and prosocial behavior: Helping when it costs you. *Psychological Science, 17*(4), 319–325. <https://doi.org/10.1111/j.1467-9280.2006.01705.x>
- Grant, A. M., & Gino, F. (2010). A little thanks goes a long way: Explaining why gratitude expressions motivate prosocial behavior. *Journal of Personality and Social Psychology, 98*(6), 946–955. <https://doi.org/10.1037/a0017935>
- Oettingen, G., Pak, H., & Schnetter, K. (2001). Self-regulation of goal setting: Turning free fantasies about the future into binding goals. *Journal of Personality and Social Psychology, 80*(5), 736–753. <https://doi.org/10.1037/0022-3514.80.5.736>
- 國史館臺灣文獻館（無日期）。〈螺鈿〉。<https://www.th.gov.tw/Epaper_Content/237/9010/>
- Kerbl, B., Kopanas, G., Leimkühler, T., & Drettakis, G. (2023). 3D Gaussian Splatting for real-time radiance field rendering. *ACM Transactions on Graphics, 42*(4), Article 139. <https://doi.org/10.1145/3592433>

© 2026 吳又又、林耘安。未經同意請勿轉載。
