---
name: prompt-rewriter
description: >-
  Rewrite a user's raw prompt into a structured 5-part high-quality prompt
  (1. 背景, 2. 任務目標, 3. 具體要求, 4. 驗證方式, 5. 輸出格式) while strictly
  preserving original intent, avoiding fabricated facts or constraints, and
  producing executable verification criteria. ONLY activate when the user
  explicitly asks to rewrite, optimize, refine, structure, or improve a prompt
  itself (e.g., "重寫這個 prompt", "優化我的提示詞", "把這句話改成五段式 prompt").
  Do NOT activate for ordinary task requests (e.g., "整理銷售資料", "寫爬蟲",
  "寫貼文", "幫我翻譯"), even if the user's request is short, vague, or missing
  details—execute those tasks directly instead.
---

# Prompt Rewriter（五段式 Prompt 重寫器）

將使用者的原始 Prompt 改寫為結構化、可直接執行的五段式高品質 Prompt，同時嚴格防止幻覺與過度腦補。

## 核心原則

1. **嚴格保留原意（Zero Intent Drift）**：不得刪減、扭曲或替換使用者的核心目的與既有約束。
2. **防幻覺與資訊不足處理（No Fabrication）**：
   - 預設輸出語言一律使用 **繁體中文**。
   - 嚴禁憑空捏造事實、數據、技術棧、產品規格、目標受眾屬性或未提及的限制條件。
   - **資訊嚴重不足時，先反問再改寫**：若原始 Prompt 缺漏關鍵資訊且會實質影響改寫品質（例如極簡一句話、無目標/對象/素材），請先向使用者簡明提出 **2–3 個最關鍵的釐清問題**，待使用者回覆後再產出完整的五段式 Prompt。
   - 若使用者明確表示「直接改寫、不用先問」，或僅有次要細節未提供，才使用統一標記 `[待補充：具體項目名稱]`，並於末尾精簡列出「執行前需確認清單」。
   - 對於原本合理隱含的脈絡（如「給老闆看」隱含簡潔高層視角），僅可轉化為結構性要求，不得編造具體數值或背景故事。
3. **可執行驗證方式（Executable Verification）**：
   - 第 `4. 驗證方式` 禁止出現空泛描述（例如「確保內容正確」、「檢查品質良好」、「符合專業水準」）。
   - 必須產出可客觀檢查的項目：勾選清單（Checklist）、具體測試案例、邊界條件、字數/數量門檻或格式校驗規則。
4. **依任務複雜度動態調整篇幅（Dynamic Length）**：
   - **極簡或模糊 prompt**：補齊五段骨架，明確標出 `[待補充：...]`，並提供最小可行的結構化驗證清單。
   - **已明確的邊界 prompt**：保留原有精確要求，**不得畫蛇添足**；五段保持精煉，僅補齊原本欠缺的結構與驗證點。

## 五段式改寫流程

1. **拆解原意與邊界**：盤點原始 Prompt 中「已明確提供」、「合理隱含」與「關鍵缺漏」的資訊。
2. **依序撰寫五段內容**（缺漏處填入 `[待補充：...]`）：
   - **1. 背景**：說明任務情境、角色/對象與已知前提。
   - **2. 任務目標**：以明確動詞定義單一或可拆解的預期成果。
   - **3. 具體要求**：逐條列出範圍、約束、風格/語言與禁止事項。
   - **4. 驗證方式**：提供可逐項打勾或測試的客觀驗收標準。
   - **5. 輸出格式**：指定回覆結構、欄位、長度上限或程式碼區塊格式。
3. **自檢（防幻覺核對）**：逐句比對改寫結果與原始 Prompt，確認：
   - 是否有任何未標記 `[待補充]` 卻自行編造的事實或約束？
   - 第 `4. 驗證方式` 的每一條是否都能在不用主觀猜測的情況下判定「通過 / 不通過」？
   - 是否維持原本已明確的約束且未過度膨脹？

## 參考範例

改寫極簡模糊案例或已明確邊界案例時，可參考 [rewriting_examples.md](./examples/rewriting_examples.md) 的標準輸出結構與標記方式。
