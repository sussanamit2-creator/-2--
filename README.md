<div dir="rtl">

# איתור טעות בתוכנית בנייה: דוח מנהלים, Sheldon Park

**סמינריון מחקרי, שיעור 6.** עבודה עם סוכן AI (Claude Code) וסבבי ביקורת של צוות אדום.

## המטלה

לאתר טעות בשרטוט קונסטרוקציה או בתוכנית בנייה, ולהגיש דוח מנהלים שמציג את הטעות, את ההשלכות שלה ואת ההמלצה לתיקון. לפי סיכום השיעור, המטרה היא גם "לשכנע את המרצה שאנחנו יודעים לחסוך לו כסף".

## הטעות שמצאנו

**הפרויקט:** שיפוץ מבנה שירותים ציבורי ב-Sheldon Park, העיר מוסקגון, מישיגן, ארה"ב. סט מכרז מ-27.08.2025, 11 גיליונות. העבודה הוזמנה במכרז אחד, יחד עם שני מבנים ב-Hartshorn Marina, וזכה בה הקבלן JWK Construction בסך $390,295.

**הטעות:** בגיליון החשמל E1 יש טבלת לוח חשמל שלא הותאמה למבנה:
- **ציוד שלא קיים במבנה:** יחידת מיזוג גג (RTU-4) ומיקרוגל.
- **הזנה חסרה:** אין מעגל לדוד החשמלי (4 קילוואט) ולשלושת מפוחי הפליטה שתוכננו בגיליון האינסטלציה (MP1).
- **לוח גדול מדי:** הלוח תוכנן לעומס של 35.2 קוו"א. לפי הערכה ראשונית, העומס בפועל הוא 5.5 עד 7.1 קוו"א, כלומר פי 5 עד 6.5 פחות.

**ראיה שמדובר בהעתקה:** באותה מסירה, אותו מהנדס תכנן נכון את מבנה Hartshorn. שם יש מעגל ייעודי לאותו דגם דוד.

**השלכות:**
- **בטיחות:** דוד של 4 קילוואט בלי מעגל ייעודי.
- **עלות:** חיסכון אפשרי של $2,000 עד $3,900, או עד $18,900 אם הלוח המועתק מחייב מעבר לחיבור תלת-פאזי.
- **ביצוע:** סיכון להוראות שינוי ולעיכובים.

**ממצאים משניים:** יש סימנים להעתקה מתבנית אצל צוות התכנון, למשל הוראה למסור תוכניות לעיריית Durango ואזכורים של מדינת מינסוטה, בשני הסטים. הם לא מוכחים כדפוס.

## הדוח הסופי

📄 **[דוח מנהלים 5.pdf](<דוח מנהלים לפי סבבי עדכון/דוח מנהלים 5.pdf>)**: הגרסה להגשה, 9 עמודים.

מבנה הדוח:
1. **תקציר מנהלים:** השורה התחתונה, הכסף, וההחלטה המבוקשת.
2. **הממצא והראיות:** איורים מסומנים מהתוכניות המקוריות, וטבלה של מה מוכח ומה לא.
3. **האם זה דפוס?** השוואה בין שני הסטים של אותו צוות.
4. **המשמעות הכספית:** החיסכון ב-Sheldon, וכדאיות של בדיקה בלתי תלויה לפי נתונים משלושה פרויקטים של העירייה.
5. **החלטות:** רשימה אחת, עם אחראי, מועד ועלות לכל החלטה.

**נספחים:** איורים ומחירים, הערכת עומס בשיטת NEC, סייגים, מקורות, וכרטיס תשובות למנכ"ל.

## תהליך העבודה וסבבי הצוות האדום

הדוח עבר ארבעה סבבי ביקורת של צוות אדום. בכל סבב, הצוות האדום כתב ביקורת, ואנחנו תיקנו את הדוח וכתבנו תגובה מפורטת לכל ממצא.

| סבב | ביקורת הצוות האדום | התגובה שלנו | הדוח אחרי התיקון | עיקר השינוי |
|---|---|---|---|---|
| 0 | | | [דוח מנהלים למנכל - ליקויים חוזרים ומכפיל כספי.pdf](<דוח מנהלים לפי סבבי עדכון/דוח מנהלים למנכל - ליקויים חוזרים ומכפיל כספי.pdf>) | הגרסה הראשונה |
| 1 | [דוח מנהלים סבב 1.html](<דוח מנהלים סבב 1.html>) | [תגובה לצוות אדום סבב 1.html](<תגובות לדוח צוות אדום/תגובה לצוות אדום סבב 1.html>) | [דוח מנהלים 2.pdf](<דוח מנהלים לפי סבבי עדכון/דוח מנהלים 2.pdf>) | הוגדר למי הדוח מיועד. נוספו שיעור תפיסה ונקודת איזון לבדיקה, וחישוב עומס. הטענה על דפוס רוככה. |
| 2 | [דוח מנהלים סבב 2.html](<דוח מנהלים סבב 2.html>) | [תגובה לצוות אדום סבב 2.html](<תגובות לדוח צוות אדום/תגובה לצוות אדום סבב 2.html>) | [דוח מנהלים 3.pdf](<דוח מנהלים לפי סבבי עדכון/דוח מנהלים 3.pdf>) | הנחה הוחלפה בנתונים משלושה פרויקטים אמיתיים. הפיילוט הוגדר כמדידה בשני שלבים. |
| 3 | [דוח מנהלים סבב 3.html](<דוח מנהלים סבב 3.html>) | [תגובה לצוות אדום סבב 3.html](<תגובות לדוח צוות אדום/תגובה לצוות אדום סבב 3.html>) | [דוח מנהלים 4.pdf](<דוח מנהלים לפי סבבי עדכון/דוח מנהלים 4.pdf>) | קריטריון הצלחה בדולרים, נקודת עצירה, והכסף בעמוד הראשון. |
| 4 | [דוח מנהלים סבב 4.html](<דוח מנהלים סבב 4.html>) | [תגובה לצוות אדום סבב 4.html](<תגובות לדוח צוות אדום/תגובה לצוות אדום סבב 4.html>) | [דוח מנהלים 5.pdf](<דוח מנהלים לפי סבבי עדכון/דוח מנהלים 5.pdf>) | תנאים לחיסכון, וכללי מדידה לפיילוט. לפי הצוות האדום, הדוח מוכן להגשה. |

**מגמת הממצאים:**
- **סבב 1:** 5 קריטיים, 8 בינוניים, 5 קלים.
- **סבב 2:** 2 קריטיים, 5 בינוניים, 5 קלים.
- **סבב 3:** 0 קריטיים, 4 בינוניים, 8 קלים.
- **סבב 4:** 0 קריטיים, 3 בינוניים, 2 קלים.

## שיטה

- קריאה מלאה של כל הגיליונות בשני סטים מאותו מכרז: Sheldon Park (11 גיליונות) ו-Hartshorn Marina (12 גיליונות).
- הצלבה בין הגיליונות של כל מקצוע: אדריכלות, אינסטלציה ומיזוג, וחשמל.
- בדיקת סטטוס בפרוטוקולים ובהודעות של עיריית מוסקגון.
- אומדן מחירים לפי מחירונים של ספקים, ונקודת איזון לבדיקה בלתי תלויה לפי מדד ענפי של 2 עד 5 אחוז מעלות הבנייה.
- כל החישובים נבדקו מחדש בכל סבב.

## מגבלות ידועות

- הדוח מבוסס על מסמכים ציבוריים בלבד. לא ידוע מה הותקן בשטח בפועל.
- הערכת העומס היא ראשונית, ולא אומתה על ידי מהנדס חשמל.
- המדד הענפי מצוטט דרך מקור משני (Kakol, 2021).
- נקודת האיזון מבוססת על שלושה פרויקטים בלבד, כולם עד כ-$600,000.
- הטעות נמצאה בתוכנית **חשמל** שהיא חלק מסט תוכניות בנייה, ולא בשרטוט קונסטרוקציה.
- ההמלצה לתיקון בדוח 5 היא בעיקר ניהולית: לדרוש גיליון E1 מתוקן. הפרטים ההנדסיים של התיקון מופיעים בנספחים:
  - לוח חד-פאזי של 100 אמפר במקום לוח תלת-פאזי עם 42 מעגלים.
  - מעגל ייעודי לדוד ומעגל למפוחים.
  - הסרה של RTU-4 ושל המיקרוגל.

## מקורות

כל המידע שנאסף מהאינטרנט במהלך העבודה:

**תוכניות ומסמכי הפרויקט (עיריית מוסקגון)**
- [Sheldon Park: סט תוכניות המכרז (27.08.2025)](https://muskegon-mi.gov/cresources/02-Sheldon-Park-Bathroom-Building-PLANS.pdf)
- [Hartshorn Marina: סט תוכניות המכרז (27.08.2025)](https://muskegon-mi.gov/cresources/03-Hartshorn-Marina-PLAN-SET.pdf)
- [Hartshorn: גיליון A112 (נספח 1)](https://muskegon-mi.gov/cresources/MUSKN_182439_Hartshorne-Combined-Set_ARCH_R25_mbrooks_SEH-Sheet-A112-FLOOR-PLAN-ROOF-PLAN-RESTROOM.pdf)
- [דף המכרז ונספח 1](https://muskegon-mi.gov/rfp-parks-building-renovations/)
- [Sheldon Park: גיליון A051 המעודכן](https://muskegon-mi.gov/cresources/A051-ARCHITECTURAL-SITE-PLAN-SHELDON-PK-092225.pdf)
- [טופס הצעת המחיר](https://muskegon-mi.gov/cresources/00-41-00-Bid-Form-092225.pdf)
- [מפרט אדריכלי (Project Manual)](https://muskegon-mi.gov/cresources/MUSKN_Architectural-Specs-Revised-090225_Hartshorn_Sheldon.pdf)
- [סדר היום של מועצת העיר, 10.11.2025](https://www.muskegon-mi.gov/documents/view/2/6302/)
- [פרוטוקול מועצת העיר, 10.11.2025](https://muskegon-mi.gov/documents/view/1/6322/)
- [כתבה על אישור החוזה (11.11.2025)](https://citizenportal.ai/articles/6766434/Michigan/Muskegon-County/Muskegon-City/City-awards-park-renovation-contract-approves-trafficdata-subscription-and-police-wage-increase)
- [הודעת העירייה על פרויקטי הבנייה של 2026 (02.02.2026)](https://muskegon-mi.gov/public-invited-to-annual-construction-season-open-house-on-february-18/)

**פרויקטים להשוואה (עיריית מוסקגון)**
- [תחנת המשטרה: סט תוכניות (23.01.2025)](https://muskegon-mi.gov/cresources/Muskegon-PD-Renovations-Bid-Set-01.23.2025.pdf)
- [תחנת המשטרה: חוזה AIA A101 (26.02.2025)](https://muskegon-mi.gov/documents/view/63/5892/)
- [תחנת המשטרה: דף המכרז](https://muskegon-mi.gov/bid-muskegon-police-department-first-floor-renovations/)
- [Pere Marquette: סט תוכניות (22.07.2024)](https://muskegon-mi.gov/cresources/Pere-Marquette-South-Restroom-Construction-Plans.pdf)
- [Pere Marquette: דף הפרויקט](https://muskegon-mi.gov/pere-marquette-south-restroom-building/)
- [Pere Marquette: פרוטוקול מועצת העיר, 27.08.2024](https://muskegon-mi.gov/documents/view/1/5379/)
- [רשימת ההסכמים המאושרים לשנת 2024](https://muskegon-mi.gov/documents/type/63/2024/)

**מדדים ענפיים ומקורות מקצועיים**
- [Kakol, D.J. "The Price Is Acceptable", CLM Magazine (08.06.2021)](https://www.theclm.org/Magazine/articles/price-is-acceptable-errors-and-omissions-design-professionals/2244)
- [NBS BSS 143: Hyatt Regency Walkways Collapse (NIST)](https://www.nist.gov/publications/investigation-kansas-city-hyatt-regency-walkways-collapse-nbs-bss-143), [DOI](https://doi.org/10.6028/NBS.BSS.143)
- [NIST: Walkway Collapse, Kansas City 1981](https://www.nist.gov/el/walkway-collapse-kansas-city-missouri-1981)
- [BuildCheck: עלות תיאום תכנון לקוי](https://buildcheck.ai/insights-case-studies/statistics-cost-poor-design-coordination-construction) (מקור מסחרי)
- [InspectMind: עלות בדיקת תוכניות](https://www.inspectmind.ai/education/constructability-review-cost) (מקור מסחרי)

**מחירים (נשלפו ב-25.11.2026, מקורות מסחריים)**
- [Zoro: לוח QO342MQ225](https://www.zoro.com/square-d-load-center-qo-42-spaces-225a-120240v-ac-convertible-main-circuit-breaker-3-phase-qo342mq225/i/G2491221)
- [Zoro: מפסק QOB330](https://www.zoro.com/square-d-miniature-circuit-breaker-qob-series-30a-3-pole-120240v-ac-qob330/i/G1705663/)
- [Schneider Electric: מפסק QOB120](https://www.se.com/us/en/product/QOB120/mini-circuit-breaker-qo-20a-1-pole-120-240vac-10ka-bolt-on/)
- [Home Depot: לוח 100 אמפר](https://www.homedepot.com/p/Square-D-QO-100-Amp-20-Space-20-Circuit-Indoor-Main-Breaker-Load-Center-with-Cover-QO120M100C/100195842)
- [HomeAdvisor: עלויות התקנת לוח](https://cost-guide-ssr.homeadvisor.com/cost/electrical/upgrade-an-electrical-panel)
- [LatestCost: עלות חיבור תלת-פאזי](https://latestcost.com/3-phase-power-installation-cost-u-s/)

**תקנים**
- NEC (NFPA 70), סעיפים 220.12, 220.14(I) ו-422.13

## כלים

- **Claude Code:** חיפוש מקורות, קריאת תוכניות, חישובים והפקת הדוחות.
- **Microsoft Word:** המרה ל-PDF.
- **Poppler (pdftoppm, pdftotext):** חיתוך איורים ובדיקת עימוד.

</div>
