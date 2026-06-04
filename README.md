# 即時文字雲

用 Firebase Firestore 即時更新的教學工具。

- **學生提交頁**：`submit.html`
- **即時展示頁**：`display.html`（用 `onSnapshot` 即時跳出新關鍵字）

資料存在 Firestore `wordcloud_words` 集合。安全規則見 `firestore.rules`。
