---
name: turnaround
description: >-
  角色三視圖生成標準作業程序（SOP 1）。負責將已確認的角色特徵規格卡轉換為標準三視圖與武器拆解生圖指令，
  嚴格遵守純白背景與「日系動漫線稿 ＋ 柔和水彩光影」風格，產出直臂 45 度 A-Pose 的正面、側面、背面三視圖及下方武器特寫，並儲存至 outputs 目錄。
---

# 角色三視圖生成規範 (SOP 1: Turnaround)

本技能負責角色設計管線的第一階段：建立角色全身與專屬武器的標準視覺基準（Model Sheet）。

---

## 1. 前置檢核 (Pre-execution Checklist)

在呼叫生圖工具前，必須確認：
- [ ] 角色特徵規格卡已獲使用者審閱核准。
- [ ] 已確認角色編號與命名（格式：`character{N}-{角色名字}`）。
- [ ] 目標資料夾已建立：`outputs/character{N}-{角色名字}/`。

---

## 2. 版面分區與姿態規範 (Layout & Pose Architecture)

畫面一律採**橫向寬幅（Landscape 16:9）**，並強制劃分為上下兩大區塊：

### 上方區塊：角色三視圖 (Upper: Character 3-View)
1. **視角排列**：由左至右依序為 **正面 (Front View)** ➔ **側面 (Side Profile)** ➔ **背面 (Back View)**。
2. **標準 3D 骨架直臂 A-Pose（嚴格約束）**：
   * **雙臂姿態**：雙臂筆直向外斜下展開約 **40～45 度**。
   * **三角留白間隔**：手臂與軀幹/長袍兩側**必須保持清晰乾淨的三角空間**，嚴禁手臂貼身或垂放於長袍邊緣，確保腰身與服裝剪裁完整呈現。
   * **手部與雙腿**：手掌自然朝內、五指放鬆斜向下方舒展；雙腿筆直直立、雙腳分開與臀肩同寬，三個視角人物等高對齊。
3. **身體無遮擋原則**：角色在上方三視圖中**雙手一律放空、不持任何武器或配件**。

### 下方區塊：專屬武器/配件拆解 (Lower: Weapon & Prop Breakdown)
1. **展示形式**：
   * **完整正視圖**：正向直立之武器/長法杖完整長度與結構。
   * **核心裝飾特寫**：武器頂部/核心構件之放大精緻特寫（如彎月晶星、符文晶石）。
2. **透視避坑原則**：
   * 嚴禁對扁平或對稱物件強制要求側面透視，避免 AI 產生幾何扭曲。

---

## 3. 提示詞工程模組 (Prompt Engineering)

提示詞必須按下列順序拼裝，確保特徵與風格不跑偏：

```text
[三視圖構圖與姿態結構]
character model sheet, turnaround, 3-view turnaround, front view, side profile view, back view, full body standing at equal height, symmetrical 3d rigging A-pose, straight arms angled outwards at 45 degrees, clear triangular gap between arms and robes, empty relaxed hands, no held props in upper section,

[下方武器拆解結構]
lower section dedicated weapon breakdown displaying straight full frontal view of [武器名稱] alongside an inset magnified close-up detail of [武器核心特徵],

[角色核心特徵 DNA]
[年齡性別定位], [髮型髮色], [眼眸顏色], [服裝剪裁與主副色系], [衣角或邊緣特殊紋飾],

[固定畫風錨定詞 (Style Lock)]
masterpiece, 2D Japanese anime character model sheet, ultra-crisp clean ink lineart, delicate smooth vector-like contours, refined modern anime facial features, sparkling multi-layered anime eyes, clean cel shading, subtle soft digital gradient shading, modern light novel official art aesthetic, high clarity digital illustration,

[背景硬性約束]
pure solid white background, completely isolated, clean white backdrop, no shadows, no ground plane, no background scenery
```

### 負向約束詞 (Negative Prompts)
```text
text, labels, captions, words, letters, watermark, signature, rough watercolor paper texture, traditional watercolor stains, blotchy paper grain, bleeding ink, mottled texture, faded washed-out lines, retro anime, children's storybook style, heavy charcoal, arms touching torso, dynamic action pose, stiff schematic, flat vector art, harsh thick outlines, distorted weapon, muddy colors, grey background, colored background, 3d render, realistic photo, extra limbs, cluttered accessories
```

---

## 4. 輸出歸檔與品質驗證 (Output & Verification)

1. **儲存路徑**：
   * 統一儲存為 `outputs/character{N}-{角色名字}/turnaround.jpg`。
2. **驗收檢核標準**：
   - [ ] 正面、側面、背面三個視角完整，且嚴格維持直臂 45 度 A-Pose 與三角間隙。
   - [ ] 下方武器全貌與核心特寫結構清晰無幾何變形。
   - [ ] 背景為純白（#FFFFFF），無任何灰底、紙質紋理或陰影。
   - [ ] **畫風檢核**：是否維持極度俐落的現代動漫數位細墨線與賽璐璐純淨光影？（無粗糙水彩紙紋、水痕暈染斑駁與毛邊）。
   - [ ] 產出後展示給使用者審閱，**必須等待使用者確認門檻 2 通過後方可進入 SOP 2**。
