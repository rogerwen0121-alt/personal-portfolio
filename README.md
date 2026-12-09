# 個人履歷網站

白色簡約風格，使用 HTML、CSS、JavaScript，包含自介、技能、經歷與三項作品。手機版採單欄布局，提供導覽選單、平滑捲動及卡片 hover 效果。

## A/B 設計比較

- A：[進度條版本 PR #1](https://github.com/rogerwen0121-alt/personal-portfolio/pull/1)，視覺化技能程度，但百分比缺乏客觀依據，保留未合併。
- B：[標籤版本 PR #2](https://github.com/rogerwen0121-alt/personal-portfolio/pull/2)，已合併至 main。選擇理由：簡潔、適合手機閱讀，避免虛構技能百分比。

## 資料來源與 AI 協作

作品摘要依使用者提供的 PLA、負排放與抗震實驗報告整理。ChatGPT 協助網站程式、版面與 GitHub 操作。三份原始報告已由使用者上傳並連結至作品集。

## 部署

GitHub Pages 已設定由 main / root 部署：[網站](https://rogerwen0121-alt.github.io/personal-portfolio/)。

## Git revert 紀錄

為練習版本還原，先建立不影響網站的測試檔案 revert-demo.txt（commit e7ee47d）。使用 `git revert e7ee47d --no-edit` 撤銷測試修改，再執行 `git push origin main`。還原 commit： [5cb7886](https://github.com/rogerwen0121-alt/personal-portfolio/commit/5cb7886d5b9ca96ae9e281c195cffa66592010c5)。結果：移除測試檔案、保留完整歷史，正式網站內容不變。
