# 2026database 班級工具工作模式

> 本筆記記錄 2026database 工作區的初始化狀態。若有正式 Obsidian vault，可將本檔移入 vault。

## 專案資訊

- 專案名稱：2026database
- 工作區：G:\我的雲端硬碟\2026database
- Firebase 專案：teachingstudy-51f4e
- Git 分支：main
- GitHub repo：https://github.com/tobyayu-rgb/2026database

## 已完成

- 建立 Firebase 設定檔：firebase.json、.firebaserc、firestore.rules
- 部署 Firestore rules
- 載入 Firebase MCP
- 建立 AGENTS.md
- 建立 README.md
- 建立 .gitignore
- 初始化 Git repo
- 建立 Codex 工作模式 skills：startup-sync、shutdown-sync、project-init-sync

## Firestore 規則摘要

目前僅開放 `wordcloud_words` collection 公開讀寫，其他文件路徑禁止讀寫。

此規則只適合課堂 demo，不適合正式學生資料或長期公開服務。

## 工作流程

開始工作時：

1. 讀取 AGENTS.md。
2. 檢查 Git 狀態。
3. 確認 Firebase MCP 是否指向 teachingstudy-51f4e。

結束工作時：

1. 檢查變更檔案。
2. 彙整本次修改。
3. 需要時再 commit / push。

## 待補

- 確認正式 Obsidian vault 路徑。
- 如需正式上線，改寫 Firestore rules，避免公開寫入。
