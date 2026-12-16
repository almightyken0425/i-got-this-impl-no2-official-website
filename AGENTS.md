# Official Website 實作指令

- 本 repo 是 Module Impl git。
- module id 是 `no2_official_website`。
- 本 module 沒有 Spec 對側。
- 本 module 沒有 Design 對側。
- 靜態頁內容就是產品真相。

## 內容邊界

- 公開頁位於 `public/index.html`。
- 頁面維持英文與繁中。
- 頁面維持深淺色主題。
- 頁面必須維持自包含。
- 禁止加入外部 JavaScript。
- 禁止加入追蹤程式。
- 禁止加入 CDN 依賴。
- 授權條款白話說明對齊 `LICENSE` 全文。
- 下載連結對齊 Impl 實作 repo 當前 remote。
- Buy Me a Coffee 連結未提供前維持明顯標記的佔位符，禁止靜默留空。
- Demo 區塊維持佔位，不得無授權自行接上實際部署連結。

## 部署

- Hosting 方案尚未拍板，待另行討論。
- 拍板前禁止加入任何 hosting 供應商設定檔。
- 部署必須取得使用者明示。
- 部署前先驗證靜態頁內容。

## 多層配對

- 配對規則以產品註冊表為準。
- 內容變動仍需回查 Product Map `no2_official_website/no2_official_website.md`。
- 跨層分支必須逐字一致。

## 指令檔維護

- `AGENTS.md` 是規則單一真相。
- `CLAUDE.md` 僅保留相容入口。
- 不在相容入口複製規則。

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
