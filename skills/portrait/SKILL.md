---
name: portrait
description: >-
  角色卡立繪生成標準作業程序（SOP 2）。負責讀取三視圖（turnaround.jpg）作為視覺參考圖（Visual Reference），
  嚴格繼承其角色 DNA、服裝剪裁與專屬武器，保持「日系動漫線稿 ＋ 柔和水彩光影」畫風，
  將角色置於通用精緻角色卡邊框內，採正視鏡頭之站姿，生成服裝 100% 一致的典藏角色卡立繪，輸出至 outputs 目錄。
---

# 角色卡立繪生成規範 (SOP 2: Portrait Card)

本技能負責角色設計管線的第二階段：**以三視圖為視覺參考圖**，繪製服裝與特徵 100% 絕對一致的**典藏角色卡立繪（Character Card Portrait）**。

---

## 1. 視覺參考圖強制綁定 (Visual Reference Binding)

為徹底杜絕純文字提示詞造成的服裝細節漂移，呼叫生圖工具時**必須強制掛載 SOP 1 產出的三視圖作為參考圖（Image Input / Reference）**：

- **參考圖路徑**：`outputs/character{N}-{角色名字}/turnaround.jpg`
- **對齊鐵律**：
  * **服裝剪裁**：領口形狀、袖型、長袍長度、收腰線條必須 1:1 完全鏡像參考圖。
  * **紋飾與飾邊**：淺金色裝飾花紋必須精確座落於與三視圖相同的底緣（Bottom Hem）與邊界處。
  * **專屬武器**：手中所持武器全貌與頂部特徵（如彎月與水晶星星），必須完全一致。
  * **調色盤**：髮色、眼瞳、長袍深藍夜空漸層，嚴格吸取參考圖之色票。

---

## 2. 構圖、邊框與姿態規範 (Composition & Pose Flexibility)

### 2.1 通用角色卡邊框 (Universal Character Card Frame)
- **版型規格**：標準縱向直式卡牌比例（Vertical 2:3 或 3:4）。
- **通用邊框架構**：
  * 畫面四周強制嵌入纖細典雅的**奇幻/動漫風格飾框（Filigree Card Border）**。
  * 框底整合專屬**卡牌銘牌（Bottom Nameplate Banner）**，以飄逸優雅的金色手寫書法字體嵌入角色名稱。
  * 框內背景為**簡約輕透的水彩漸層色彩（Soft Watercolor Wash）**，去除過多死白，襯托角色主體。

### 2.2 站姿定位與個性化姿態空間 (Standing Pose Flexibility)
為確保長袍垂直剪裁、衣角金色紋飾與身形比例與三視圖完全一致，立繪**一律採用站姿（Standing Pose）**，並依角色個性保留姿態調整彈性：

| 角色性格 / 職業類型 | 建議站姿風格 (Pose Styles) | 視覺範例 |
| :--- | :--- | :--- |
| **文靜 / 典雅法師型** | 微側身優雅站姿、雙手持杖於前或自然垂立、溫柔凝視鏡頭 | 優雅沉靜型（雙手托法杖） |
| **自信 / 英勇戰士型** | 挺拔站姿、單手扶腰、武器斜立於身側、堅定自信看向鏡頭 | 英武挺拔型（單手扶腰或扶劍） |
| **敏捷 / 神秘遊俠型** | 輕盈重心微移、單手反持武器、披風微揚、銳利眼神正視鏡頭 | 輕靈神秘型（側身按刃） |

> **核心共通鐵律**：無論姿勢如何變化，**頭部與眼神必須正面看向鏡頭（Looking at Viewer / Direct Eye Contact）**，且**全身或大半身服裝必須完整入鏡，不得切斷衣角金色紋飾**。

---

## 3. 提示詞工程模組 (Prompt Engineering)

```text
[參考圖綁定指令 (Reference Input)]
Based on the attached character model sheet image [turnaround.jpg], maintain 100% exact visual consistency in character face, hair, clothing cut, golden hem embroidery, and weapon design,

[卡牌與構圖規格]
masterpiece, official character card portrait, vertical 2:3 collectible card format, enclosed within an elegant universal celestial filigree card frame,

[角色姿態與眼神約束 (Looking at Viewer)]
full-body standing pose, [角色個性化站姿描述, 例如: standing gracefully in slight 3/4 angle holding weapon with both hands], head turned to front, looking directly at the viewer, direct eye contact, serene and calm expression,

[框內背景與銘牌]
interior filled with soft translucent watercolor starlight wash in simple pale indigo and gentle ambient glow, bottom nameplate cleanly displaying character name "[角色名字]" in artistic flowing golden calligraphy,

[固定畫風約束 (嚴格鎖定現代日系動漫賽璐璐)]
masterpiece, delicate 2D Japanese anime linework, ultra-crisp clean ink outlines, refined modern anime eyes and facial features, clean vibrant cel shading with smooth subtle digital gradient shading, modern light novel official character art, high clarity digital illustration,

[負向約束詞]
rough watercolor paper texture, traditional watercolor stains, blotchy paper grain, bleeding ink, mottled texture, faded washed-out lines, retro anime, children's storybook style, looking away, closed eyes, photorealistic, 3d render, thick oil painting, blurry lineart, rough sketch, lack of card border, sitting pose, altered costume design, missing gold trim, wrong weapon, cropped body
```

---

## 4. 輸出與驗收標準 (Output & Verification)

1. **儲存路徑**：
   * 統一儲存為 `outputs/character{N}-{角色名字}/portrait.jpg`。
2. **驗收清單 (Checklist)**：
   - [ ] 是否與當前角色的 `turnaround.jpg` 視覺對比，確認服裝、袖型、金邊紋飾 100% 完全相符？
   - [ ] 是否完整包含通用角色卡邊框與底部角色銘牌？
   - [ ] 角色是否清晰看向鏡頭（Direct Eye Contact）？
   - [ ] **畫風檢核**：是否完全符合現代日系動漫賽璐璐規範？（墨線清晰俐落、上色純淨通透、無粗糙水彩紙紋雜點與水痕斑駁）。
   - [ ] 交付成果等待使用者驗收反饋（確認門檻 3）。
