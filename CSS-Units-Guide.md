# מדריך יחידות מידה ב-CSS

## תוכן עניינים
1. [סוגי יחידות מידה](#סוגי-יחידות-מידה)
2. [יחידות אבסולוטיות](#יחידות-אבסולוטיות)
3. [יחידות יחסיות](#יחידות-יחסיות)
4. [% - אחוזים](#---אחוזים)
5. [em ו-rem](#em-ו-rem)
6. [vw ו-vh](#vw-ו-vh)
7. [vmin ו-vmax](#vmin-ו-vmax)
8. [ch ו-ex](#ch-ו-ex)
9. [יחידות חדשות (svh, lvh, dvh)](#יחידות-חדשות-svh-lvh-dvh)
10. [פונקציות שימושיות](#פונקציות-שימושיות)
11. [מתי להשתמש במה?](#מתי-להשתמש-במה)
12. [דוגמאות מעשיות](#דוגמאות-מעשיות)

---

## סוגי יחידות מידה

ב-CSS יש **שני סוגים** עיקריים של יחידות מידה:

| סוג | תיאור | דוגמאות |
|-----|-------|---------|
| **אבסולוטיות** | גודל קבוע שלא משתנה | `px`, `cm`, `mm`, `in` |
| **יחסיות** | גודל שמשתנה יחסית למשהו אחר | `%`, `em`, `rem`, `vw`, `vh` |

---

## יחידות אבסולוטיות

### **px - Pixels (פיקסלים)**

היחידה הנפוצה ביותר - גודל קבוע.

```css
.box {
  width: 200px;
  height: 100px;
  font-size: 16px;
  border: 2px solid black;
}
```

### יחידות אבסולוטיות נוספות (נדיר להשתמש)

| יחידה | תיאור | שווה ל- |
|-------|-------|---------|
| `cm` | סנטימטר | 37.8px |
| `mm` | מילימטר | 3.78px |
| `in` | אינץ' | 96px |
| `pt` | נקודה (הדפסה) | 1.33px |

```css
/* בדרך כלל רק להדפסה */
@media print {
  body {
    font-size: 12pt;
  }
}
```

---

## יחידות יחסיות

### טבלת סיכום

| יחידה | יחסית ל... | שימוש עיקרי |
|-------|------------|--------------|
| `%` | אלמנט ההורה | רוחב, גובה, margin, padding |
| `em` | גודל הגופן של ההורה | ריווחים, גופנים |
| `rem` | גודל הגופן של ה-root (html) | גופנים, ריווחים |
| `vw` | 1% מרוחב ה-viewport | רוחב רספונסיבי |
| `vh` | 1% מגובה ה-viewport | גובה מסך מלא |
| `vmin` | 1% מהמימד הקטן יותר | עיצוב מאוזן |
| `vmax` | 1% מהמימד הגדול יותר | עיצוב מאוזן |
| `ch` | רוחב התו "0" | רוחב שדות טקסט |

---

## % - אחוזים

**יחסי לאלמנט ההורה**

```css
.parent {
  width: 800px;
  height: 400px;
}

.child {
  width: 50%;      /* 400px (חצי מההורה) */
  height: 25%;     /* 100px (רבע מההורה) */
  margin: 5%;      /* יחסי לרוחב ההורה */
  padding: 10%;    /* יחסי לרוחב ההורה */
}
```

### 📌 חשוב לדעת:

1. **width** - יחסי לרוחב ההורה
2. **height** - יחסי לגובה ההורה (ההורה חייב גובה מוגדר!)
3. **margin & padding** - תמיד יחסיים ל**רוחב** ההורה (גם למעלה ולמטה!)

### דוגמה - Layout רספונסיבי:

```css
.container {
  width: 90%;           /* 90% מהדף */
  max-width: 1200px;    /* אבל לא יותר מ-1200px */
  margin: 0 auto;       /* מרכוז */
}

.sidebar {
  width: 30%;
}

.main-content {
  width: 70%;
}
```

### דוגמה - יחס תמונה (Aspect Ratio):

```css
.video-container {
  width: 100%;
  padding-bottom: 56.25%;  /* יחס 16:9 */
  position: relative;
}

.video-container iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
```

---

## em ו-rem

### **em** - יחסי לגודל הגופן של ההורה

```css
.parent {
  font-size: 20px;
}

.child {
  font-size: 1.5em;    /* 30px (20 × 1.5) */
  padding: 2em;        /* 60px (30 × 2) - יחסי לגופן של עצמו! */
  margin: 1em;         /* 30px */
}
```

### ⚠️ בעיית ה-em - הצטברות:

```css
.level1 {
  font-size: 1.2em;    /* 19.2px (16 × 1.2) */
}

.level2 {
  font-size: 1.2em;    /* 23px (19.2 × 1.2) */
}

.level3 {
  font-size: 1.2em;    /* 27.6px (23 × 1.2) - גדל והולך! */
}
```

---

### **rem** - יחסי לגודל הגופן של ה-root (html)

**הפתרון לבעיית ההצטברות!**

```css
html {
  font-size: 16px;     /* ברירת מחדל */
}

.element {
  font-size: 1.5rem;   /* תמיד 24px (16 × 1.5) */
  padding: 2rem;       /* תמיד 32px (16 × 2) */
  margin: 1rem;        /* תמיד 16px */
}
```

### 🔑 טריק - Base 10:

```css
html {
  font-size: 62.5%;    /* 10px (16 × 0.625) */
}

body {
  font-size: 1.6rem;   /* 16px - חזרה לגודל רגיל */
}

.title {
  font-size: 2.4rem;   /* 24px - קל לחשב! */
}

.small {
  font-size: 1.2rem;   /* 12px */
}
```

### השוואה em vs rem:

```css
html {
  font-size: 16px;
}

.parent {
  font-size: 20px;
}

.child-em {
  font-size: 1.5em;    /* 30px (יחסי להורה - 20 × 1.5) */
}

.child-rem {
  font-size: 1.5rem;   /* 24px (יחסי ל-html - 16 × 1.5) */
}
```

| יחידה | יחסי ל... | יתרון | חיסרון |
|-------|-----------|-------|--------|
| `em` | גופן ההורה | קומפוננטות סקיילבליות | מסתבך עם קינון |
| `rem` | גופן ה-root | צפוי ועקבי | פחות גמיש |

---

## vw ו-vh

### **vw** - Viewport Width (רוחב החלון)

`1vw` = 1% מרוחב חלון הדפדפן

```css
.full-width {
  width: 100vw;        /* רוחב מלא של החלון */
}

.half-width {
  width: 50vw;         /* חצי מרוחב החלון */
}

.responsive-title {
  font-size: 5vw;      /* גופן שגדל עם המסך */
}
```

### **vh** - Viewport Height (גובה החלון)

`1vh` = 1% מגובה חלון הדפדפן

```css
.full-screen {
  height: 100vh;       /* גובה מלא של החלון */
  width: 100vw;
}

.hero-section {
  min-height: 100vh;   /* סקציה בגובה מסך מלא */
}

.half-screen {
  height: 50vh;        /* חצי גובה המסך */
}
```

### דוגמאות:

```css
/* Hero Section - מסך מלא */
.hero {
  width: 100vw;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-image: url('hero.jpg');
  background-size: cover;
}

/* טקסט רספונסיבי */
.hero h1 {
  font-size: 8vw;      /* גדל ומתכווץ עם המסך */
}

/* או עם clamp לשליטה טובה יותר */
.hero h1 {
  font-size: clamp(2rem, 8vw, 6rem);
}
```

### ⚠️ בעיה עם 100vw:

`100vw` כולל את ה-scrollbar, מה שיכול לגרום לגלילה אופקית!

```css
/* ❌ עלול לגרום לגלילה אופקית */
.element {
  width: 100vw;
}

/* ✅ פתרון */
.element {
  width: 100%;
}

/* או */
body {
  overflow-x: hidden;
}
```

---

## vmin ו-vmax

### **vmin** - המימד הקטן יותר

`1vmin` = 1% מהמימד הקטן יותר (רוחב או גובה)

### **vmax** - המימד הגדול יותר

`1vmax` = 1% מהמימד הגדול יותר (רוחב או גובה)

### דוגמה:

```
מסך 1200px × 800px:
- 1vmin = 8px (1% מ-800)
- 1vmax = 12px (1% מ-1200)

מסך 600px × 900px (פורטרט):
- 1vmin = 6px (1% מ-600)
- 1vmax = 9px (1% מ-900)
```

### שימושים:

```css
/* ריבוע שתמיד נכנס במסך */
.square {
  width: 50vmin;
  height: 50vmin;
}

/* טקסט שנראה טוב בכל כיוון */
.text {
  font-size: 5vmin;
}

/* לוגו שתמיד נראה */
.logo {
  width: 20vmin;
  height: 20vmin;
}
```

---

## ch ו-ex

### **ch** - רוחב התו "0"

מושלם לרוחב שדות טקסט ופסקאות!

```css
/* שדה שמתאים ל-20 תווים */
input {
  width: 20ch;
}

/* פסקה באורך קריאה אופטימלי */
p {
  max-width: 65ch;     /* 45-75 תווים מומלץ לקריאה */
}

/* טלפון */
input[type="tel"] {
  width: 15ch;
}

/* כרטיס אשראי */
input.credit-card {
  width: 19ch;         /* 16 ספרות + 3 רווחים */
}
```

### **ex** - גובה האות "x"

פחות נפוץ, שימושי לטיפוגרפיה מדויקת.

```css
.superscript {
  vertical-align: 1ex;
}
```

---

## יחידות חדשות (svh, lvh, dvh)

יחידות חדשות שפותרות בעיות במובייל!

### הבעיה עם vh במובייל:

בדפדפנים מובייליים, `100vh` לא תמיד שווה לגובה הנראה כי:
- סרגל הכתובות משתנה בגלילה
- יש סרגל כלים למטה

### הפתרון - יחידות Viewport חדשות:

| יחידה | תיאור |
|-------|-------|
| `svh` | **Small** - הגובה הקטן ביותר (עם כל הסרגלים) |
| `lvh` | **Large** - הגובה הגדול ביותר (בלי סרגלים) |
| `dvh` | **Dynamic** - משתנה דינמית עם הסרגלים |

```css
/* המומלץ למובייל */
.hero {
  height: 100dvh;      /* מתאים את עצמו */
}

/* או עם fallback */
.hero {
  height: 100vh;       /* fallback לדפדפנים ישנים */
  height: 100dvh;      /* דפדפנים חדשים */
}

/* סקשן שלא יחרוג */
.section {
  min-height: 100svh;  /* תמיד נכנס במסך */
}
```

### אותו דבר לרוחב:
- `svw`, `lvw`, `dvw`
- `svmin`, `lvmin`, `dvmin`
- `svmax`, `lvmax`, `dvmax`

---

## פונקציות שימושיות

### **calc()** - חישובים

```css
.sidebar {
  width: 300px;
}

.main {
  width: calc(100% - 300px);    /* שאר המקום */
}

.element {
  width: calc(50vw - 2rem);     /* ערבוב יחידות! */
  padding: calc(1rem + 5px);
  font-size: calc(1rem + 0.5vw);
}
```

### **min()** - הקטן מבין

```css
.container {
  width: min(90%, 1200px);     /* הקטן יותר מ-90% או 1200px */
}

.title {
  font-size: min(5vw, 3rem);   /* לא יגדל מעבר ל-3rem */
}
```

### **max()** - הגדול מבין

```css
.element {
  width: max(50%, 300px);      /* לפחות 300px */
}

.text {
  font-size: max(1rem, 2vw);   /* לפחות 1rem */
}
```

### **clamp()** - טווח (הכי שימושי!)

`clamp(מינימום, מועדף, מקסימום)`

```css
/* גופן רספונסיבי עם גבולות */
h1 {
  font-size: clamp(1.5rem, 5vw, 4rem);
  /* מינימום: 1.5rem
     מועדף: 5vw
     מקסימום: 4rem */
}

/* רוחב container */
.container {
  width: clamp(300px, 90%, 1200px);
}

/* ריווח רספונסיבי */
.section {
  padding: clamp(1rem, 5vw, 3rem);
}
```

### דוגמאות clamp נפוצות:

```css
/* טיפוגרפיה רספונסיבית */
:root {
  --text-xs: clamp(0.75rem, 1.5vw, 0.875rem);
  --text-sm: clamp(0.875rem, 1.8vw, 1rem);
  --text-base: clamp(1rem, 2vw, 1.125rem);
  --text-lg: clamp(1.125rem, 2.5vw, 1.25rem);
  --text-xl: clamp(1.25rem, 3vw, 1.5rem);
  --text-2xl: clamp(1.5rem, 4vw, 2rem);
  --text-3xl: clamp(2rem, 5vw, 3rem);
}

body {
  font-size: var(--text-base);
}

h1 {
  font-size: var(--text-3xl);
}

h2 {
  font-size: var(--text-2xl);
}
```

---

## מתי להשתמש במה?

### 📐 **רוחב וגובה**

| מצב | יחידה מומלצת |
|-----|--------------|
| רוחב קבוע | `px` |
| רוחב יחסי להורה | `%` |
| רוחב יחסי למסך | `vw` |
| מסך מלא | `100vh` / `100dvh` |
| Container | `%` + `max-width` בpx |

```css
/* Container מושלם */
.container {
  width: min(90%, 1200px);
  margin: 0 auto;
}
```

### 🔤 **גופנים**

| מצב | יחידה מומלצת |
|-----|--------------|
| גודל בסיסי | `rem` |
| גודל רספונסיבי | `clamp()` עם vw |
| קומפוננטה סקיילבלית | `em` |

```css
/* הגדרה בסיסית */
html {
  font-size: 16px;
}

/* גופנים */
body {
  font-size: 1rem;
}

h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}
```

### 📦 **Margin & Padding**

| מצב | יחידה מומלצת |
|-----|--------------|
| ריווח קבוע | `px` או `rem` |
| ריווח רספונסיבי | `clamp()` |
| ריווח יחסי לגופן | `em` |

```css
.card {
  padding: clamp(1rem, 3vw, 2rem);
  margin-bottom: 1.5rem;
}

.button {
  padding: 0.75em 1.5em;  /* יחסי לגודל הכפתור */
}
```

### 📝 **רוחב טקסט**

```css
/* אורך שורה אופטימלי */
p, article {
  max-width: 65ch;
}

/* שדות קלט */
input[type="email"] {
  width: min(100%, 30ch);
}
```

---

## דוגמאות מעשיות

### 1️⃣ Hero Section רספונסיבי

```css
.hero {
  min-height: 100vh;
  min-height: 100dvh;  /* fallback למובייל */
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: clamp(2rem, 5vw, 5rem);
}

.hero h1 {
  font-size: clamp(2rem, 8vw, 6rem);
  margin-bottom: 0.5em;
}

.hero p {
  font-size: clamp(1rem, 2.5vw, 1.5rem);
  max-width: 60ch;
  text-align: center;
}
```

### 2️⃣ Layout רספונסיבי

```css
.page-layout {
  display: grid;
  grid-template-columns: minmax(250px, 25%) 1fr;
  gap: clamp(1rem, 3vw, 2rem);
  padding: clamp(1rem, 3vw, 2rem);
  min-height: 100vh;
}

.sidebar {
  /* תופס 25% אבל לפחות 250px */
}

.main-content {
  max-width: 80ch;
}

@media (max-width: 768px) {
  .page-layout {
    grid-template-columns: 1fr;
  }
}
```

### 3️⃣ כרטיסים (Cards)

```css
.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
  gap: clamp(1rem, 3vw, 2rem);
  padding: clamp(1rem, 5vw, 3rem);
}

.card {
  padding: clamp(1rem, 3vw, 2rem);
  border-radius: clamp(0.5rem, 1vw, 1rem);
}

.card h3 {
  font-size: clamp(1.25rem, 3vw, 1.75rem);
  margin-bottom: 0.5em;
}

.card p {
  font-size: clamp(0.875rem, 2vw, 1rem);
}
```

### 4️⃣ Typography Scale רספונסיבי

```css
:root {
  /* Fluid Typography */
  --font-size-sm: clamp(0.8rem, 0.17vw + 0.76rem, 0.89rem);
  --font-size-base: clamp(1rem, 0.34vw + 0.91rem, 1.19rem);
  --font-size-md: clamp(1.25rem, 0.61vw + 1.1rem, 1.58rem);
  --font-size-lg: clamp(1.56rem, 1vw + 1.31rem, 2.11rem);
  --font-size-xl: clamp(1.95rem, 1.56vw + 1.56rem, 2.81rem);
  --font-size-xxl: clamp(2.44rem, 2.38vw + 1.85rem, 3.75rem);
  
  /* Fluid Spacing */
  --space-xs: clamp(0.25rem, 0.5vw, 0.5rem);
  --space-sm: clamp(0.5rem, 1vw, 1rem);
  --space-md: clamp(1rem, 2vw, 2rem);
  --space-lg: clamp(2rem, 4vw, 4rem);
  --space-xl: clamp(4rem, 8vw, 8rem);
}

body {
  font-size: var(--font-size-base);
}

h1 { font-size: var(--font-size-xxl); }
h2 { font-size: var(--font-size-xl); }
h3 { font-size: var(--font-size-lg); }
h4 { font-size: var(--font-size-md); }

section {
  padding: var(--space-lg) var(--space-md);
}
```

### 5️⃣ טופס רספונסיבי

```css
.form {
  width: min(100%, 500px);
  margin: 0 auto;
  padding: clamp(1rem, 5vw, 3rem);
}

.form-group {
  margin-bottom: 1.5rem;
}

.form label {
  font-size: clamp(0.875rem, 2vw, 1rem);
  margin-bottom: 0.5em;
  display: block;
}

.form input,
.form textarea {
  width: 100%;
  padding: clamp(0.5rem, 2vw, 0.75rem);
  font-size: 1rem;
  border: 2px solid #ddd;
  border-radius: 0.5rem;
}

.form input[type="email"] {
  max-width: 35ch;
}

.form input[type="tel"] {
  max-width: 20ch;
}

.form button {
  padding: 0.75em 2em;
  font-size: clamp(1rem, 2vw, 1.125rem);
}
```

---

## טבלת השוואה מסכמת

| יחידה | יחסית ל... | שימוש מומלץ | דוגמה |
|-------|------------|-------------|-------|
| `px` | קבוע | גבולות, צללים, דברים קטנים | `border: 1px` |
| `%` | הורה | רוחב יחסי | `width: 50%` |
| `em` | גופן ההורה | ריווחים בקומפוננטות | `padding: 1em` |
| `rem` | גופן root | גופנים, ריווח גלובלי | `font-size: 1.5rem` |
| `vw` | רוחב viewport | רוחב רספונסיבי | `width: 80vw` |
| `vh` | גובה viewport | גובה מסך מלא | `height: 100vh` |
| `dvh` | viewport דינמי | מובייל | `height: 100dvh` |
| `vmin` | מימד קטן | ריבועים, לוגו | `width: 50vmin` |
| `ch` | רוחב "0" | רוחב טקסט | `max-width: 65ch` |

---

## סיכום - הכללים

1. **גופנים** → `rem` או `clamp(rem, vw, rem)`
2. **רוחב container** → `%` + `max-width` או `min(90%, 1200px)`
3. **מסך מלא** → `100vh` / `100dvh`
4. **ריווחים** → `rem` או `clamp()`
5. **רוחב טקסט** → `ch` למקסימום
6. **גבולות וצללים** → `px`
7. **כפתורים וקומפוננטות** → `em` לpadding

**המפתח לעיצוב רספונסיבי: שלב יחידות! 🚀**

```css
/* הדוגמה המושלמת */
.container {
  width: min(90%, 1200px);
  padding: clamp(1rem, 5vw, 3rem);
  margin: 0 auto;
}

h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}

p {
  font-size: 1rem;
  max-width: 65ch;
}
```
