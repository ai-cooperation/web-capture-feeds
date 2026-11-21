# web-capture-feeds

官方新聞室的新聞稿清單，只含標題、日期、連結三個欄位，不含內文。
清單由固定腳本從各公司公開的新聞列表頁讀取，每日更新；各篇新聞稿的著作權屬原發布者。

| 檔案 | 來源 |
|---|---|
| `feeds/sompo_hd.json` | Sompo Holdings 英文新聞稿 https://www.sompo-hd.com/en/news/ |
| `feeds/munichre_news.json` | Munich Re 新聞稿 https://www.munichre.com/en/company/media-relations/media-information-and-corporate-news.html |

格式：JSON 陣列，新到舊，最多 60 筆。

```json
[{"date": "2026-11-12", "title": "Quarterly statement 3/2026", "link": "https://..."}]
```

本 repo 的內容由程式產生，請勿手動修改。
