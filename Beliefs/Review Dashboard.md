---
type: dashboard
---

> [!info] Voraussetzung
> Dieses Dashboard benötigt das Community-Plugin **Dataview**. Die Template-Dateien werden über den Dateinamen-Filter (`!contains(file.name, "Template")`) aus den Tabellen ausgeschlossen.

## 🔔 Fällige Reviews

Alle Beliefs, deren `review_date` heute oder in der Vergangenheit liegt, älteste zuerst:

```dataview
TABLE
  topic AS "Thema",
  truncate(position, 60) AS "Position",
  confidence AS "Confidence",
  review_date AS "Review fällig"
FROM "Beliefs"
WHERE type = "belief"
  AND !contains(file.name, "Template")
  AND review_date != null
  AND date(review_date) <= date(today)
SORT review_date ASC
```

## 🗂️ Beliefs pro Nische

Alle Beliefs gruppiert nach `niche`, mit Anzahl pro Themenbereich:

```dataview
TABLE
  length(rows) AS "Anzahl",
  rows.file.link AS "Beliefs"
FROM "Beliefs"
WHERE type = "belief"
  AND !contains(file.name, "Template")
GROUP BY niche AS "Nische"
SORT length(rows) DESC
```
