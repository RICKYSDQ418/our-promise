# 我们的约定

夫妻约定打卡：每天勾选有没有做到，没做到罚款、做了加分、犯规扣分；老婆每天给心情打分；每天出报告，每周日结算。

- 网页：GitHub Pages（`index.html`）
- 数据：Firebase Firestore，打开网页直接用，不用登录；所有设备看到同一份记录
- 配置：`firebase-config.js`

数据结构（Firestore）：`config/main` 约定和罚款设置 · `days/{日期}` 每天的打卡 · `mood/{日期}` 老婆的心情 · `meta/payments` 每周结算记录。
