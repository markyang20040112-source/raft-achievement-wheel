**繁體中文** · [English](README.en.md)

<p align="left">
  <a href="https://markyang20040112-source.github.io/raft-achievement-wheel/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
      <img src="assets/banner-light.svg" alt="《Raft》全成就命運轉盤網站" width="100%" />
    </picture>
  </a>
</p>

<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-badges-dark.svg" />
    <img src="assets/pipeline-badges-light.svg" alt="使用步驟：選分類與配重模式、轉出下一項目標、照提示達成後打勾、掃碼或雲端同步進度" />
  </picture>
</p>

> 主線全破（例如剛打完一周目）卻對著剩下還沒解完的成就發愁，不知道下一個該先挑戰哪一個？把挑目標這件事交給動態權重命運轉盤，當成一邊補齊全成就一邊遊玩的小遊戲網站。

**[▶ 立即開啟《Raft》全成就命運轉盤網站](https://markyang20040112-source.github.io/raft-achievement-wheel/)**（免註冊、免安裝，打開瀏覽器即可使用）

[實戰畫面](#showcase) · [主要功能](#features) · [跨裝置同步](#sync) · [本機開啟與資料說明](#more)

---

<a id="showcase"></a>
## 實戰畫面一覽

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/showcase/01-wheel-and-list.png" alt="動態權重轉盤與雙欄主畫面" width="100%" />
      <br />
      <strong>動態權重轉盤與成就總覽</strong>：依全球達成率自動分配扇區大小，左側轉盤與右側清單即時連動。
    </td>
    <td width="50%" valign="top">
      <img src="assets/showcase/02-winner-modal.png" alt="抽中目標與解法提示彈窗" width="100%" />
      <br />
      <strong>抽中目標與解法提示</strong>：轉出挑戰項目後立刻顯示條件說明，達成後一鍵打勾結算。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/showcase/03-filter-search.png" alt="分類篩選與中英雙語搜尋" width="100%" />
      <br />
      <strong>分類篩選與即時搜尋</strong>：可用中英文關鍵字或分類標籤篩選候選池，並標示隱藏成就。
    </td>
    <td width="50%" valign="top">
      <img src="assets/showcase/04-sync-modal.png" alt="手機掃碼跨裝置同步" width="100%" />
      <br />
      <strong>免登入跨裝置接續</strong>：掃描即時產生的 QR 碼，立刻把電腦上的成就進度帶到手機查看。
    </td>
  </tr>
</table>

---

<a id="features"></a>
## 為什麼用這個網站挑成就？

* **依全球達成率動態配重**：支援「Steam 全球達成率比重」（從容易入手的先抽起）、「均等機率」、「專挑稀有的反向地獄挑戰」與「自訂權重」，隨時切換挑戰節奏。
* **一鍵組出本輪目標池**：可隨機洗牌抽出一批待完成成就、只針對單一遊戲分類開轉，或自由勾選想放進轉盤的項目。
* **轉出即看解法提示，破關後再打勾**：每次轉出結果都會附上達成條件與隱藏成就標註；順利破關再打勾，系統會自動從未完成池移除並重算進度條。
* **電腦與手機都順手**：寬螢幕採左轉盤右清單雙欄並排，手機與窄視窗會自動提供切換分頁，一邊玩遊戲一邊看攻略也不擁擠。

---

<a id="sync"></a>
## 免登入也能跨裝置接續進度

* **手機掃碼一秒同步**：不用註冊任何帳號，按下「跨裝置／手機同步」即可將目前勾選進度與輪盤設定壓縮成專屬網址與 QR 碼，手機相機一掃就能接著看。
* **私有雲端自動雙向同步（選配）**：若常在多台電腦與手機切換遊玩，也可綁定自己的 GitHub 私有雲端存檔空間，勾選變更時自動上傳與拉取最新進度，並隨時支援純文字匯出／匯入備份。

---

> **免責申明**：本轉盤抽出結果純屬命運與大海的指引，不代表最佳成就蒐集順序；若連續轉出超地獄長期成就，純屬個人運氣問題，本站概不負責…

<a id="more"></a>
<details>
<summary>想在自己電腦開啟，或查看資料來源說明？</summary>

### 本機開啟方式

```bash
git clone https://github.com/markyang20040112-source/raft-achievement-wheel.git
cd raft-achievement-wheel
```

下載後直接以瀏覽器開啟目錄內的 `index.html` 即可運作，無須安裝任何額外套件或建置環境。

### 資料來源與致謝

* 成就譯名、圖示與達成條件整理自 [Raft 官方中文 Fandom Wiki 成就頁面](https://raft.fandom.com/zh/wiki/%E6%88%90%E5%B0%B1?variant=zh-tw)。
* 全球玩家達成率比重參考 Steam 官方統計與 Exophase 平台公開數據交叉比對。

</details>

---

[《Raft》Steam 官方商店頁](https://store.steampowered.com/app/648800/Raft/) · [MIT License](LICENSE)
