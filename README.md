# מגרש המשחקים של עמית

שער כניסה למשחקי דפדפן ולמיני־פרויקטים, עם תצוגה מותאמת לטלפון ולמחשב. כל כרטיס מוביל לפרויקט שפורסם ב־GitHub Pages.

**האתר** — https://amitshe.github.io/

## הוספה למסך הבית

באייפון פותחים את האתר ב־Safari ובוחרים **שיתוף ← הוספה למסך הבית**. באנדרואיד פותחים אותו ב־Chrome ובוחרים בתפריט **התקנת אפליקציה** או **הוספה למסך הבית**. לשער הכניסה יש אייקון משלו.

## מה נמצא באתר

- [Amy’s English · האנגלית של איימי](https://amitshe.github.io/amys-english/) — מתרגלים אנגלית ב־18 טיסות קצרות. צובעים אותיות, מזהים תמונות לפי מה ששומעים ומקשטים אי במדבקות. [קוד מקור](https://github.com/AmitShe/amys-english).
- [MOKO · שיקוי היער](https://amitshe.github.io/moko/) — מחברים שני מרכיבים זהים ואוספים לשיקוי גם את כל מה שביניהם. 150 חידות קצרות ואתגר יומי. [קוד מקור](https://github.com/AmitShe/moko).
- [KITSU · אגם המראות](https://amitshe.github.io/kitsu/) — שלוש דקות על פני אגם קסום, עם שליטת אצבע אחת, להבות זהב, קוצים וכוח שועל. [קוד מקור](https://github.com/AmitShe/kitsu).

- [איי החשבון](https://amitshe.github.io/shon-islands/) — סופרים עד עשר, משלימים דפוסים ומתרגלים 11 זוגות של אותיות דפוס בעזרת 66 מילים מאוירות, שאלות חזרה ורצפים לפי סדר האלף־בית. [קוד מקור](https://github.com/AmitShe/shon-islands).
- [Midnight Protocol · פרוטוקול חצות](https://amitshe.github.io/midnight-protocol/) — משחק הישרדות ואקשן בתלת־ממד: שלוש דקות על גג בעיר ניאון, שדרוגים אקראיים ורובוטים עם בעיות בגישה. מתאים למחשב ולשליטת מגע. [קוד מקור](https://github.com/AmitShe/midnight-protocol).
- [מאפיית הכפל](https://amitshe.github.io/multiplication-bakery/) — תרגול כפל וחילוק לפי לוח הכפל עד 10×10 עם מגשי עוגיות. [קוד מקור](https://github.com/AmitShe/multiplication-bakery).
- [מוסך הזיכרון](https://amitshe.github.io/memory-garage/) — משחק קלפים עם כלי רכב וזוג נוסף בכל שלב. [קוד מקור](https://github.com/AmitShe/memory-garage).
- [כדור בעננים](https://amitshe.github.io/cloud-kick/) — שלושה אתגרי כיוון ותזמון לגילאי 5–6 עם ספיידרמן, כדורגל, מטוס ומנוף. [קוד מקור](https://github.com/AmitShe/cloud-kick).
- [Tidelight](https://amitshe.github.io/tidelight/) — משחק מגע עם מגדלור וסירות.
- [דיסקו פיג׳מות](https://amitshe.github.io/pajama-disco/) — משחק ריקוד מוזיקלי שנוצר עבור איימי.
- [קוד המקור של Tidelight](https://github.com/AmitShe/tidelight) ו[קוד המקור של דיסקו פיג׳מות](https://github.com/AmitShe/pajama-disco) נמצאים בריפוזיטוריז נפרדים.

- [FTO Quest](https://amitshe.github.io/fto-quest/) — לומדה אינטראקטיבית בעברית עם תנועות, אתגרי התחלה ומעבדת תרגול. [קוד מקור](https://github.com/AmitShe/fto-quest).

## צילומי מסך

<p align="center">
  <img src="screenshots/mobile.jpg" alt="שער הכניסה בתצוגת טלפון" width="230">
  <img src="screenshots/desktop.jpg" alt="שער הכניסה בתצוגת מחשב" width="600">
</p>

## הוספת פרויקט

כל משחק חדש מקבל ריפוזיטורי משלו ב־GitHub, עם `README.md` מלא שכולל הוראות וצילומי מסך, ואייקון ייחודי לקיצור במסך הבית. מפרסמים אותו ב־GitHub Pages ומוודאים שאפשר לשחק בו בטלפון בלי התחברות. הכללים המלאים למי שמתחזק את האתר נמצאים ב־`AGENTS.md`.

1. מוסיפים תמונת תצוגה של המשחק לתיקיית `assets/`.
2. משכפלים אחד מכרטיסי `project-card` בתוך `project-grid` בקובץ `index.html`.
3. מעדכנים בכרטיס את קישור המשחק החי, הכותרת, התיאור וטקסט התמונה. בוחרים ערך `data-category` שתואם לסוג המשחק וערך `data-player` של `shon`, `amy` או `amit`. בפורטל בוחרים קודם מי משחק, ואחר כך סגנון מתוך הסגנונות הזמינים לאותה בחירה. מעבר לשחקן אחר מחזיר את סינון הסגנון ל״הכול״.
4. מעדכנים את רשימת המשחקים ב־README הזה. המונה באתר מחושב מהכרטיסים שמוצגים.
5. דוחפים את השינוי לענף `main`, ומוודאים שהקישור פועל באתר לאחר פרסום GitHub Pages.

## הפעלה מקומית

אין שלב בנייה. מתוך תיקיית הפרויקט:

```sh
python3 -m http.server 8000
```

פותחים את http://localhost:8000/ בדפדפן.

## מבנה הפרויקט

- `index.html` מכיל את התוכן וקישורי הפרויקטים.
- `styles.css` מגדיר את הפריסה, הטיפוגרפיה והמצבים לטלפון ולמחשב.
- `assets/` מכילה תמונות תצוגה, סמל וגופנים. רישיון הגופן נמצא ב־`assets/rubik-license.txt`.
- `screenshots/` מכילה צילומי מסך לתיעוד.

האתר סטטי ומתפרסם משורש ענף `main` באמצעות GitHub Pages. הקובץ `.nojekyll` מבקש הגשה ישירה של הקבצים.
