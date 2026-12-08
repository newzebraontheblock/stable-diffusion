# Setup guide: Postpartum Healing Dashboard (about 15 minutes)

## 1. Import
1. In Notion's sidebar, click **Import** (under Settings or the "..." menu).
2. Choose **Text & Markdown**.
3. Upload **Postpartum Healing Dashboard.zip**.
4. You get one page with five databases and four guide pages inside it.
   If any appear as separate pages instead, drag them into the dashboard page.

## 2. Set the column types in "Daily check-ins"
Click each column name, then **Edit property → Type**:

| Column | Type |
|---|---|
| Date | Date |
| Physical, Emotional, Energy, Pain, Sleep hours, Water glasses | Number |
| Bleeding | Select |
| Symptoms, Red flags, Self-care | Multi-select |
| Medication, Notes, Small win | Text |

Add these options so they're ready to tap:
- **Bleeding:** None, Spotting, Light, Moderate, Heavy
- **Red flags:** Fever, Soaking a pad an hour, Clots bigger than an egg, Severe headache, Vision changes, Chest pain, Short of breath, One-sided leg pain or swelling, Wound red hot or oozing, Foul-smelling discharge, Thoughts of harming myself or baby
- **Symptoms:** Cramping, Perineal soreness, Incision pain, Breast engorgement, Sore nipples, Swelling, Headache, Constipation, Haemorrhoids, Night sweats, Leaking urine, Hair loss, Anxiety, Tearful, Irritable
- **Self-care:** Drank water, Took meds, Sitz bath or peri bottle, Short walk, Pelvic floor, Nap, Ate a real meal, Showered, Asked for help, Time outside

## 3. Add the formulas
Click **+** at the end of the columns, choose **Formula**, name it, and paste.

**Health score** (out of 10)
```
round((prop("Physical") * 0.25 + prop("Emotional") * 0.25 + prop("Energy") * 0.15 + (10 - prop("Pain")) * 0.2 + min(10, prop("Sleep hours") / 7 * 10) * 0.15) * 10) / 10
```

**Status**
```
if(prop("Health score") >= 7, "On track", if(prop("Health score") >= 5, "Needs attention", "Tough day"))
```

**Alert**
```
if(!empty(prop("Red flags")), "Red flag: call your midwife, GP or 111 today", if(prop("Bleeding") == "Heavy", "Heavy bleeding: get help if soaking a pad an hour", if(prop("Pain") >= 8, "High pain: tell your provider", if(prop("Emotional") <= 3, "Low day: talk to someone you trust", ""))))
```

**Day** (change the date to your baby's birthday)
```
dateBetween(prop("Date"), parseDate("2026-11-26"), "days") + 1
```

## 4. Make the graphs
1. In **Daily check-ins**, click **+** next to the view name, choose **Chart**, then **Line**.
2. X-axis: **Date**. Y-axis: **Health score** (Sum).
3. Add more line charts the same way for Pain, Sleep hours and Water glasses.

## 5. Other column types
- **Milestones:** Category = Select, Target week = Number, Status = Status (Not started / In progress / Reached), Date reached = Date.
- **Appointments:** Date = Date, With = Select.
- **Questions for my provider:** Asked = Checkbox.
- **Win jar:** Date = Date. Tip: switch to **Gallery** view for a jar of cards.

## 6. Finish
- Delete the three example check-in rows.
- On your phone, add the dashboard to **Favourites** so it's one tap away.

## Selling it
When it's set up in your own Notion: **Share → Publish → turn on "Allow duplicate as template"** and copy the link. That link is what buyers get.
