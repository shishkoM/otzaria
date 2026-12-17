# אוצריא וממשקי התוספים · מסירת פיתוח

[הוראות מחייבות לאייג׳נטים](../AGENTS.md) · [יומן שינויים](AGENT-CHANGES.md)

**כלל הרשאה מחייב — הבהרת המשתמש (17.12.2026):** במאגרים שבבעלות המשתמש (למשל `shishkoM/*` לאחר אימות הבעלות), ציבוריים או פרטיים, מותר ליצור קבצים, Issues ו־PRs במסגרת המשימה המאושרת ללא בקשת אישור נפרדת לכל יצירה. במאגר ציבורי חיצוני שאינו בבעלותו, ובפרט במאגר רשמי (upstream) כמו [Otzaria/otzaria](https://github.com/Otzaria/otzaria), אסור בשום פנים ואופן לפתוח או ליצור Issue או PR, כולל טיוטה או פתיחה מחדש, ללא בקשה או אישור מפורש לפעולה וליעד המסוימים. אם התוסף זקוק לשינוי בממשק או ביכולת של אוצריא, היעד הנכון לבקשה הוא המאגר הרשמי של אוצריא ולא הפורק האישי, ורק לאחר אישור/בקשה מפורשת. הרשאת GitHub כללית אינה אישור לפתיחה במאגר חיצוני. אם לא ניתנה בקשה מפורשת, מכינים טיוטה פרטית וממתינים לאישור. כשבקשה מפורשת כבר ניתנה אין צורך באישור כפול; אם הבעלות אינה ברורה, מבררים. ההקלה במאגרים האישיים אינה הרשאה למיזוג, להפצה או לפעולה מחוץ למשימה. לפני כל עבודה קוראים את ההוראות, מסמך הפיתוח המלא והדיווחים העדכניים בענף התיעוד הקובע; בודקים את ענף העבודה והמצב בפועל. מדווחים על כל שינוי, כולל כשל ושינוי מקומי. הבהרה זו גוברת על הנוסח הקודם לגבי כלל המאגרים הציבוריים.

**המשתמש שנותן את ההנחיות ל־AI הוא הסמכות העליונה בהחלטות הפרויקט.** אם בקשתו סותרת את התיעוד, גם כשמדובר בהחלטה קודמת או בכלל שמוגדר כמחייב, עוצרים את הפעולה שבמחלוקת. מציגים למשתמש מה כתוב בתיעוד ומה ביקש כעת, שואלים אותו כיצד לפעול וממתינים לתשובתו. לאחר ההכרעה פועלים לפי תשובתו ומתעדים את ההחלטה.

**17 בדצמבר 2026** · [קוד הייחוס e0293da1](https://github.com/Otzaria/otzaria/commit/e0293da15e5f3a0bcbe2fe9e67a5b9ab687bc2cf)

**המסמך מתאר את ממשקי אוצריא הרשמית מנקודת המבט של מפתחי התוספים.** בסיס הפורק בענף `dev` בעת הבדיקה היה [4fe1973a](https://github.com/shishkoM/otzaria/commit/4fe1973a4ae098d03b6b3eb8b080b2b0915ee8d7). יש לאמת כל יכולת מול [הקוד הרשמי](https://github.com/Otzaria/otzaria/tree/dev) ובגרסת היישום המותקנת.

ברירת המחדל היא עבודה בתוסף. שינוי בליבת המארח דורש בקשה מפורשת ודיון ממוקד בממשק החסר. ההפצה היציבה האחרונה שאותרה היא [0.9.98.3+809](https://github.com/Otzaria/otzaria/releases/tag/0.9.98.3%2B809). דף הבית דורש 0.9.99, והקטלוג תומך גם במארח ללא קריאה במנות.

[המאגר הרשמי](https://github.com/Otzaria/otzaria) · [ענף dev](https://github.com/Otzaria/otzaria/tree/dev) · [הפורק](https://github.com/shishkoM/otzaria) · [הפצות רשמיות](https://github.com/Otzaria/otzaria/releases) · [תרומות החשבון](https://github.com/Otzaria/otzaria/pulls?q=is%3Apr+author%3AshishkoM)

בזמן הבדיקה לא נמצא PR פתוח מאת `shishkoM` במאגר אוצריא. ארבעת השינויים הבאים נמצאים ב־`dev`. אין צורך להגיש אותם מחדש. בדיקת התנהגות במארח נתמך עדיין נדרשת.

| תאריך המיזוג | דיון ושינוי | תוצאה מעשית |
|---|---|---|
| 6.12 | [#6664](https://github.com/Otzaria/otzaria/issues/6664) · [PR #6665](https://github.com/Otzaria/otzaria/pull/6665) | גישה ל־`volume` של אוצר החכמה בקריאה בלבד. כותרת העץ עשויה כבר להכיל כרך. מגבלת מספר העמודות לשאילתה נשארה. |
| 16.12 | [#7229](https://github.com/Otzaria/otzaria/issues/7229) · [PR #7428](https://github.com/Otzaria/otzaria/pull/7428) | `library.getBooksPage` עם `categoryPath`, סמן, סינון לפי מקור והרשאת `library.books.read`. ברירת מחדל 200 ועד 500. החלפת ספרייה או מסנן פוסלת סמן. |
| 17.12 | [#7433](https://github.com/Otzaria/otzaria/issues/7433) · [PR #7434](https://github.com/Otzaria/otzaria/pull/7434) | `icons.resolve` לסמלי אוצריא ו־Fluent בצבע חלונית כלים, בהרשאת `app.info.read`. תוסף דף הבית מכיר את הממשק. |
| 17.12 | [#7546](https://github.com/Otzaria/otzaria/issues/7546) · [החלטת מיקום](https://github.com/Otzaria/otzaria/issues/7546#issuecomment-7763906800) · [PR #7553](https://github.com/Otzaria/otzaria/pull/7553) | העדפת כרטיסייה חדשה נשמרת לכל תוסף זכאי. המארח פותח ישירות בקצה השמאלי ובחלון הנכון. לא משנים את מיקום כל פתיחות הספרים. |

## מדיניות תאימות והיסטוריה

- [#6764](https://github.com/Otzaria/otzaria/issues/6764) נסגר ללא שינוי של מדיניות הגרסה. תמיכה במופעים מרובים מסומנת לגרסה הבאה. קיום קוד ב־`dev`, תוסף פיתוח ואישור התקנה מהחנות הם שלושה מצבים שונים. בהתקנות יש לבדוק זמינות בפועל של היכולת ואת המניפסט.
- תשתית קודמת כללה [זהות ספר לפי מזהה וסוג #699](https://github.com/Otzaria/otzaria/pull/699), [התאמת PDF לרוחב #771](https://github.com/Otzaria/otzaria/pull/771), [הרחבת API ותיעוד #914](https://github.com/Otzaria/otzaria/pull/914), [סרגל צר #950](https://github.com/Otzaria/otzaria/pull/950), [אתר הבטא של היברובוקס #2801](https://github.com/Otzaria/otzaria/pull/2801) ו־[אתר ההורדות #3150](https://github.com/Otzaria/otzaria/pull/3150). אלה מוזגו. [#689](https://github.com/Otzaria/otzaria/pull/689) ו־[#816](https://github.com/Otzaria/otzaria/pull/816) נסגרו ללא מיזוג. אין להסיק מכך לבדו שהיכולת חסרה כיום.
- דיונים נוספים כוללים [תוספים ו־API #3195](https://github.com/Otzaria/otzaria/issues/3195), [נתוני היברו ואוצר החכמה #1304](https://github.com/Otzaria/otzaria/issues/1304), [פרטי ספרי אוצר החכמה #2091](https://github.com/Otzaria/otzaria/issues/2091), [ביוגרפיות #5203](https://github.com/Otzaria/otzaria/issues/5203), [פלוס בעיון #1840](https://github.com/Otzaria/otzaria/issues/1840), [גלילה ב־PDF #2960](https://github.com/Otzaria/otzaria/issues/2960) ו־[הדבקת מראה מקום כקישור #7426](https://github.com/Otzaria/otzaria/issues/7426). הדיון האחרון עדיין פתוח.
- לפני שינוי SDK עתידי רצוי להפריד אבחנה מהצעת מימוש. למשל, בכרטיסים חסר מנגנון כתיבה מותנית שיכול להבטיח עקביות בין כל הגרסאות. בהעתקה נקייה נדרשת בדיקת ממשק מורשה ללוח. אלו צרכים לדיון אם יתבקשו.

### הבחנה בין כותרת אוצר החכמה לזהות התוסף (אימות upstream)

- [Otzaria PR #5687](https://github.com/Otzaria/otzaria/pull/5687) (מוזג ב־25.11.2026 בעקבות [#2091](https://github.com/Otzaria/otzaria/issues/2091)) שינה את `ExternalLibraryBook.title` במארח: כאשר קיים כרך שונה מהשם, כותרת התצוגה כוללת שם וכרך. השם הגולמי נשמר ב־`catalogTitle`. לעומת זאת `PluginBookIdentity.bookIdOf` ו־`toJson` בחוזה התוספים ממשיכים להשתמש בשם הקטלוג המקורי, ללא הכרך. [קוד זהות הספר ב־dev שנבדק](https://github.com/Otzaria/otzaria/blob/e0293da15e5f3a0bcbe2fe9e67a5b9ab687bc2cf/lib/plugins/models/plugin_book_identity.dart) · [מודל הספר](https://github.com/Otzaria/otzaria/blob/e0293da15e5f3a0bcbe2fe9e67a5b9ab687bc2cf/lib/models/books.dart).
- אין להסיק משינוי `book.title` במארח שכל תשובת API לתוסף מכילה שם מורכב. [#6665](https://github.com/Otzaria/otzaria/pull/6665) חשף את עמודת `volume` בשאילתת מסד, והקטלוג 302 משתמש ביכולת זו תוך תאימות לקטלוג ישן. לשמור כרך בתצוגה בלי להכפילו ובלי לשנות מזהים יציבים. אין דרישה במסמך זה לפתוח PR חדש או לשנות את המימוש הקיים.

## בדיקות תאימות לתוספים

- **קריאת ספרים במנות** · יש להמשיך גם אחרי מנה קטנה עד לקבלת `nextCursor: null`. החלפת ספרייה או מסנן מחייבת התחלה מחדש. כשל באמצע הקריאה אינו מצדיק שמירת רשימה חלקית.
- **כרכים** · בדקו מסד ישן בלי עמודת כרך, כרך ריק וכותרת שכבר כוללת כרך. אין לשכפל כרך בכותרת.
- **סמלים** · יש לבדוק שמות לא מוכרים לצד שמות תקינים, את צבע הכלים בשתי ערכות נושא ותאימות למארח ללא `icons.resolve`.
- **לחיצה על הפלוס** · יש לאמת לחיצה אחת מהירה ולחיצות רצופות בשני חלונות, בחירת החלון הנכון, פתיחה בקצה השמאלי ומניעת כפל פתיחה באירוע `plugin.page_opened`.

## מפתח משימות ובקשות מיזוג

המצב נבדק ב־17 בדצמבר 2026. בפריט פתוח מופיע מועד העדכון האחרון, ובפריט שנסגר מופיע מועד המיזוג או הסגירה. לפני שינוי נוסף יש לבדוק את המצב בקישורים.

| פריט | נושא | מצב | תאריך בישראל |
|---|---|---|---|
| [PR #7553](https://github.com/Otzaria/otzaria/pull/7553) | פתיחת דף בית ישירות מהפלוס בקצה השמאלי | מוזג | 2026-12-17 |
| [Issue #7546](https://github.com/Otzaria/otzaria/issues/7546) | החלטה על מיקום הכרטיסייה | סגור | 2026-12-17 |
| [PR #7434](https://github.com/Otzaria/otzaria/pull/7434) | ממשק לסמלי כלים ו־Fluent בצבע המקורי | מוזג | 2026-12-17 |
| [Issue #7433](https://github.com/Otzaria/otzaria/issues/7433) | בקשת גישה לסמלים | סגור | 2026-12-17 |
| [PR #7428](https://github.com/Otzaria/otzaria/pull/7428) | קריאת ספרים במנות עם סמן המשך | מוזג | 2026-12-16 |
| [Issue #6764](https://github.com/Otzaria/otzaria/issues/6764) | גרסת סף למופעים מרובים | סגור | 2026-12-06 |
| [PR #6665](https://github.com/Otzaria/otzaria/pull/6665) | שדה כרך באוצר החכמה לתוספים | מוזג | 2026-12-06 |
| [Issue #6664](https://github.com/Otzaria/otzaria/issues/6664) | בקשת חשיפת הכרך | סגור | 2026-12-06 |
| [Issue #3195](https://github.com/Otzaria/otzaria/issues/3195) | ממשקים לתוספים | סגור | 2026-12-03 |
| [PR #3150](https://github.com/Otzaria/otzaria/pull/3150) | אתר הורדת ספרי היברובוקס | מוזג | 2026-10-24 |
| [PR #2801](https://github.com/Otzaria/otzaria/pull/2801) | אתר הבטא של היברובוקס | מוזג | 2026-10-19 |
| [PR #950](https://github.com/Otzaria/otzaria/pull/950) | סרגל עליון בחלון צר | מוזג | 2026-09-02 |
| [PR #914](https://github.com/Otzaria/otzaria/pull/914) | הרחבות SDK ותיעוד | מוזג | 2026-08-27 |
| [PR #816](https://github.com/Otzaria/otzaria/pull/816) | העברת נתונים ופתיחת תוסף אחר | נסגר ללא מיזוג | 2026-08-19 |
| [PR #771](https://github.com/Otzaria/otzaria/pull/771) | התאמת PDF לרוחב | מוזג | 2026-08-12 |
| [PR #699](https://github.com/Otzaria/otzaria/pull/699) | זהות ספר עקבית לפי מזהה וסוג | מוזג | 2026-08-04 |
| [PR #689](https://github.com/Otzaria/otzaria/pull/689) | חיפוש ספר לפי מזהה | נסגר ללא מיזוג | 2026-08-03 |
