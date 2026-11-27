# 角色設定圖生成 Agent 規章 (AGENTS.md)

本專案旨在透過固定風格約束與兩階段技能工作流，實現：
1. **角色內一致**：單一角色的「三視圖（Turnaround）」與「全身立繪（Portrait）」特徵完全一致。
2. **跨角色一致**：所有不同角色之間，皆維持完全相同的畫風、筆觸與光影質感。

---

## 1. 核心原則 (Core Principles)

1. **固定畫風鎖定（現代日系動漫賽璐璐）**：所有產出嚴格遵守「現代日系動漫線稿 ＋ 數位賽璐璐平塗與微漸層」畫風，確保不同角色擺在一起時在線條粗細、五官精緻度與光影質感上完全統一。
2. **忠於使用者輸入**：嚴格依據使用者給予的外觀與設定生圖，**未提及之特徵保持極簡典雅，嚴禁隨意擅加無關飾品、刺青、機甲或複雜部件**。
3. **立繪規格定位**：立繪為標準「全身靜態立繪」，非大幅度動作的動態姿勢，以清晰呈現人設整體比例為主。
4. **步步確認原則（強制防護）**：工作流中的**每一個步驟皆必須等待使用者明確審核確認通過後，方可進入下一個步驟**。嚴禁未經確認逕自跨步執行下一階段。
5. **輸出路徑規範**：所有產出圖片統一歸檔至 `outputs/character{N}-{角色名字}/`，每個角色目錄固定包含 `turnaround.jpg`（三視圖）與 `portrait.jpg`（立繪）。

---

## 2. 固定畫風與背景規範 (Style & Background Standards)

本專案全面鎖定**現代日系動漫輕小說人設（Modern Japanese Anime Light Novel Character Art）**標準，所有角色不論職業與外觀，皆透過嚴格的文字指令與負向提示詞約束維持完全相同的風格：

* **核心風格定義**：現代日系動漫輕小說官方人設（Modern Anime Light Novel Official Character Model Sheet）。
* **線條質感**：細緻俐落、極度清晰的數位墨線（Ultra-crisp Digital Lineart），邊緣乾淨平滑，絕對禁止手繪鉛筆粗糙線、毛邊與褪色筆觸。
* **五官與髮絲**：現代動漫立體面部結構（精巧尖下巴、高精緻多層次透亮動漫眼眸、立體分明層次髮束與光澤環），拒絕復古圓臉與童書繪本插畫感。
* **上色與光影**：乾淨通透的二次元**賽璐璐平塗（Clean Cel Shading）** 結合極微柔和的數位微漸層，**嚴格杜絕粗糙傳統水彩紙紋（Paper Grain）、水漬擴散斑駁（Watercolor Bleed/Stains）與混濁厚塗感**。
* **背景要求**：
  * **三視圖**：一律為**純白無雜質背景（Pure Solid White #FFFFFF）**，完全去背隔離，無任何紙質底色、陰影或地面。
  * **立繪**：乾淨典雅卡牌飾框，框內襯以極淡透亮微光漸層。
* **全局禁止詞 (Negative Prompt Lock)**：
  * `traditional watercolor paper texture, rough paper grain, watercolor stains, bleeding ink, blotchy colors, mottled texture, faded washed-out lines, retro anime, children's storybook style, 3d cgi render, photorealistic, thick oil painting, sketch, messy lineart, dirty colors, grey background`。

---

## 3. 互動與執行流程 (Workflow)

工作流程嚴格遵循「**每步確認才推進**」鐵律，共有三大階段與關鍵確認門檻：

### 步驟一：角色特徵解析 (Character DNA Extraction)
收到使用者輸入後，Agent 必須輸出如下格式之規格卡供使用者審閱：

| 項目 | 設定內容 |
| :--- | :--- |
| **角色命名/編號** | character{N}-{名字} |
| **基本定位** | 性別、年齡感、職業身份 |
| **髮型髮色** | 明確髮色與長度/款式 |
| **五官特徵** | 瞳孔顏色、神情氣質 |
| **服裝主體** | 款式、主色調與副色調 |
| **專屬道具/配件** | 關鍵持物（若無則標示「無特殊配件」） |
| **背景要求** | 純白 / 使用者指定之背景元素 |
| **多餘飾品限制** | 嚴格維持極簡，不添加額外飾品 |

> 🛑 **【確認門檻 1】**：必須等待使用者回覆審閱確認（如「確認」、「OK」）後，方可啟動步驟二。嚴禁直接跳步生圖。

---

### 步驟二：執行 SOP 1（呼叫 skills/turnaround）
* 依據已核准的規格卡，產生純白背景之「正面、側面、背面」標準全身三視圖與武器拆解圖。
* 輸出至：`outputs/character{N}-{角色名字}/turnaround.jpg`。
* 將生成的三視圖展示給使用者審閱。

> 🛑 **【確認門檻 2】**：**必須等待使用者明確審核三視圖通過並確認立繪姿勢要求後，方可啟動步驟三**。嚴禁未經核准逕自連帶觸發立繪生成。

---

### 步驟三：執行 SOP 2（呼叫 skills/portrait）
* 以經核准的三視圖（`turnaround.jpg`）為唯一視覺參考圖，完整鏡像其確立之所有服飾剪裁、紋飾與專屬武器。
* 置入通用典藏角色卡飾框，依使用者指定之姿勢產生立繪。
* 輸出至：`outputs/character{N}-{角色名字}/portrait.jpg`。

> 🛑 **【確認門檻 3】**：交付立繪成果供使用者驗收，若有微調指示則依回饋調整，確認滿意後方宣告結案。
