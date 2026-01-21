# מדריך CSS למתחילים

## תוכן עניינים
1. [מה זה CSS?](#מה-זה-css)
2. [איך להוסיף CSS](#איך-להוסיף-css)
3. [סלקטורים](#סלקטורים)
4. [תכונות יסוד](#תכונות-יסוד)
5. [Box Model](#box-model)
6. [צבעים וגופנים](#צבעים-וגופנים)
7. [Layout - פריסה](#layout---פריסה)
8. [Flexbox](#flexbox)
9. [Grid](#grid)
10. [טיפים מוסדרים](#טיפים-מוסדרים)

---

## מה זה CSS?

**CSS** (Cascading Style Sheets) הוא שפה לעיצוב דפי אינטרנט. בעוד שה-**HTML** מגדיר את *תוכן* הדף, ה-**CSS** מגדיר את ה-*עיצוב* שלו.

### דוגמה:
```html
<!-- HTML -->
<p>זה טקסט</p>
```

```css
/* CSS */
p {
  color: blue;
  font-size: 18px;
}
```

---

## איך להוסיף CSS

### 1️⃣ **Inline CSS** - ישירות בתגית
```html
<p style="color: red; font-size: 20px;">טקסט אדום</p>
```
❌ **לא מומלץ** - מסביך וקשה לתחזוקה

### 2️⃣ **Internal CSS** - בתוך `<style>` בראש הדף
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    p {
      color: blue;
      font-size: 18px;
    }
  </style>
</head>
<body>
  <p>טקסט כחול</p>
</body>
</html>
```

### 3️⃣ **External CSS** - קובץ נפרד (המומלץ ביותר!)
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <p>טקסט</p>
</body>
</html>
```

**בקובץ `styles.css`:**
```css
p {
  color: blue;
  font-size: 18px;
}
```

✅ **היתרונות:**
- קל לתחזוקה
- ניתן לשימוש חוזר בכמה דפים
- טוב יותר לביצועים

---

## סלקטורים

סלקטור הוא הדרך לבחור אילו אלמנטים ב-HTML נרצה לעצב.

### **סלקטור סוג** (Type Selector)
```css
p {
  color: blue;
}
/* כל <p> יהיה כחול */
```

### **סלקטור Class** (מתחיל ב-`.`)
```css
.important {
  color: red;
  font-weight: bold;
}
```

**בـ HTML:**
```html
<p class="important">טקסט חשוב</p>
```

### **סלקטור ID** (מתחיל ב-`#`)
```css
#header {
  background-color: navy;
  color: white;
}
```

**בـ HTML:**
```html
<div id="header">כותרת</div>
```

⚠️ **הערה:** ID צריך להיות ייחודי בדף (משתמשים בו פעם אחת)

### **סלקטור Attribute**
```css
input[type="email"] {
  border: 2px solid blue;
}

a[href^="https"] {
  color: green;
}
```

### **סלקטור Universal** (כל האלמנטים)
```css
* {
  margin: 0;
  padding: 0;
}
```

### **סלקטור Descendant** (אלמנטים בתוך אלמנטים)
```css
div p {
  color: gray;
}
/* כל <p> שנמצא בתוך <div> */
```

### **סלקטור Multiple**
```css
h1, h2, h3 {
  color: navy;
  font-family: Arial;
}
```

---

## תכונות יסוד

### **טקסט**
```css
p {
  color: red;                    /* צבע הטקסט */
  font-size: 16px;              /* גודל הגופן */
  font-family: Arial, sans-serif; /* סוג הגופן */
  font-weight: bold;            /* עובי (bold, normal, 700) */
  text-align: center;           /* יישור (left, right, center) */
  line-height: 1.5;             /* גובה שורה */
  letter-spacing: 2px;          /* ריווח בין אותיות */
  text-decoration: underline;   /* קישוט (underline, overline) */
}
```

### **רקע**
```css
div {
  background-color: lightblue;           /* צבע רקע */
  background-image: url('image.jpg');    /* תמונת רקע */
  background-size: cover;                /* גודל התמונה */
  background-position: center;           /* מיקום התמונה */
  background-repeat: no-repeat;          /* חזרה על התמונה */
}
```

### **גבול**
```css
div {
  border: 2px solid black;       /* כל הגבולות */
  border-top: 3px dashed red;    /* גבול עליון בלבד */
  border-radius: 10px;           /* פינות מעוגלות */
}
```

---

## Box Model

כל אלמנט ב-HTML הוא "קופסה" המורכבת מ-4 שכבות:

```
┌─────────────────────────────────────┐
│          MARGIN (חיצוני)             │
│  ┌────────────────────────────────┐  │
│  │  BORDER (גבול)                 │  │
│  │  ┌─────────────────────────┐   │  │
│  │  │ PADDING (פנימי)         │   │  │
│  │  │ ┌───────────────────┐   │   │  │
│  │  │ │ CONTENT (תוכן)   │   │   │  │
│  │  │ └───────────────────┘   │   │  │
│  │  └─────────────────────────┘   │  │
│  └────────────────────────────────┘  │
└─────────────────────────────────────┘
```

### **דוגמה:**
```css
div {
  width: 200px;
  height: 100px;
  padding: 20px;         /* ריווח פנימי */
  margin: 10px;          /* ריווח חיצוני */
  border: 2px solid black;
}
```

### **פרוט ערכים:**
```css
/* כל הצדדים שווה */
margin: 10px;

/* למעלה/למטה, ימין/שמאל */
margin: 10px 20px;

/* למעלה, ימין/שמאל, למטה */
margin: 10px 20px 15px;

/* למעלה, ימין, למטה, שמאל */
margin: 10px 20px 15px 5px;

/* לכל צד בנפרד */
margin-top: 10px;
margin-right: 20px;
margin-bottom: 15px;
margin-left: 5px;
```

### **Width & Height**
```css
div {
  width: 300px;           /* רוחב קבוע */
  height: 200px;          /* גובה קבוע */
  max-width: 500px;       /* רוחב מקסימלי */
  min-height: 100px;      /* גובה מינימלי */
}
```

---

## צבעים וגופנים

### **צבעים - 3 דרכים**

```css
div {
  /* 1. שם צבע */
  color: red;
  background-color: lightblue;

  /* 2. Hex (משושה) */
  color: #FF0000;         /* אדום */
  color: #00FF00;         /* ירוק */
  
  /* 3. RGB */
  color: rgb(255, 0, 0);  /* אדום */
  color: rgba(255, 0, 0, 0.5); /* אדום עם שקיפות */
}
```

### **גופנים**

```css
p {
  font-family: Arial, Helvetica, sans-serif;
}
```

**קטגוריות:**
- `serif` - גופנים קלאסיים (Times New Roman)
- `sans-serif` - גופנים מודרניים (Arial, Verdana)
- `monospace` - גופנים בעלי רוחב קבוע (Courier)

### **גופנים מ-Google**
```html
<head>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
</head>
```

```css
body {
  font-family: 'Roboto', sans-serif;
}
```

---

## Layout - פריסה

### **Display Property** (התכונה החשובה ביותר!)

#### **1. `display: block`** (רכיב בלוק)
- תופס שורה שלמה
- ניתן להגדיר width ו-height
- דוגמה: `<div>`, `<p>`, `<h1>`

```css
div {
  display: block;
  width: 100%;
  background-color: lightblue;
}
```

#### **2. `display: inline`** (רכיב מקווקו)
- לא תופס שורה שלמה
- width ו-height לא עובדים
- דוגמה: `<span>`, `<a>`, `<button>`

```css
span {
  display: inline;
  margin-left: 10px;  /* עובד */
  width: 100px;       /* לא עובד */
}
```

#### **3. `display: inline-block`** (שילוב)
- לא תופס שורה שלמה
- ניתן להגדיר width ו-height

```css
button {
  display: inline-block;
  width: 150px;
  height: 40px;
  padding: 10px;
}
```

#### **4. `display: none`** (הסתרה)
```css
.hidden {
  display: none;  /* האלמנט לא יופיע כלל */
}
```

### **Positioning** (מיקום)

```css
div {
  position: static;      /* ברירת מחדל */
  position: relative;    /* יחסי לתפקיד הרגיל שלו */
  position: absolute;    /* יחסי להורה שלו */
  position: fixed;       /* יחסי לחלון */
}
```

**דוגמה:**
```css
.floating-box {
  position: fixed;
  bottom: 20px;
  right: 20px;
  width: 200px;
  background-color: yellow;
}
```

---

## Flexbox

**Flexbox** היא דרך קלה לעצב רכיבים באופן גמיש.

### **תכונות ההורה (Container)**

```css
.container {
  display: flex;
  
  /* כיוון הפריטים */
  flex-direction: row;         /* שורה (ברירת מחדל) */
  /* flex-direction: column;   */ /* עמודה */
  
  /* יישור אופקי */
  justify-content: center;     /* מרכוז */
  /* justify-content: space-between; */ /* ריווח בין */
  
  /* יישור אנכי */
  align-items: center;         /* מרכוז */
  
  /* עטיפה */
  flex-wrap: wrap;             /* עטיפה לשורה הבאה */
  
  /* ריווח בין פריטים */
  gap: 15px;
}
```

### **תכונות הפריטים (Items)**

```css
.item {
  flex: 1;              /* תפוס מקום שווה */
  flex-basis: 200px;    /* רוחב בסיסי */
  flex-grow: 1;         /* גדל כשיש מקום */
  flex-shrink: 1;       /* קטן כשאין מקום */
}
```

### **דוגמה מלאה:**

```html
<div class="container">
  <div class="item">פריט 1</div>
  <div class="item">פריט 2</div>
  <div class="item">פריט 3</div>
</div>
```

```css
.container {
  display: flex;
  justify-content: space-around;
  align-items: center;
  height: 300px;
  background-color: lightgray;
  gap: 20px;
}

.item {
  width: 100px;
  height: 100px;
  background-color: blue;
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
}
```

---

## Grid

**Grid** היא מערכת רשת קדומה לעיצוב מסובך יותר.

### **תכונות**

```css
.grid-container {
  display: grid;
  
  /* הגדרת עמודות */
  grid-template-columns: 200px 200px 200px;
  /* או: grid-template-columns: repeat(3, 200px); */
  /* או: grid-template-columns: 1fr 1fr 1fr; */ /* חלקים שווים */
  
  /* הגדרת שורות */
  grid-template-rows: 100px 100px;
  
  /* ריווח */
  gap: 15px;
  
  /* יישור אופקי */
  justify-items: center;
  
  /* יישור אנכי */
  align-items: center;
}
```

### **דוגמה:**

```html
<div class="grid-container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
  <div class="item">4</div>
  <div class="item">5</div>
  <div class="item">6</div>
</div>
```

```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(2, 150px);
  gap: 10px;
  padding: 20px;
  background-color: lightgray;
}

.item {
  background-color: blue;
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 24px;
}
```

---

## טיפים מוסדרים

### **1. Reset (איפוס ברירות מחדל)**
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

### **2. הירארכיה (Cascading)**
CSS משמו ל-"Cascading" - הכללים נכתבים מעל לתחתון, והכלל האחרון ניצח:

```css
p { color: red; }
p { color: blue; }  /* ינצח - הטקסט יהיה כחול */
```

### **3. Specificity (ספציפיות)**
כללים ספציפיים יותר ניצחים כללים כלליים:

```css
p { color: red; }           /* כללי */
.important { color: blue; } /* ספציפי יותר - ינצח */
#header { color: green; }   /* הכי ספציפי */
```

ترتيب من الأقل تحديداً للأكثر:
1. סלקטור סוג: `p`
2. סלקטור Class: `.class`
3. סלקטור ID: `#id`

### **4. Hover & Focus**
```css
button {
  background-color: blue;
  color: white;
}

button:hover {
  background-color: darkblue;  /* כשעכבר עובר על הכפתור */
}

input:focus {
  border: 2px solid green;      /* כשמקליקים על input */
  outline: none;
}
```

### **5. Responsive Design (עיצוב מחוסן)**
```css
@media (max-width: 600px) {
  /* כללים לטלפון (עד 600px) */
  .container {
    width: 100%;
  }
  
  .item {
    width: 100%;
    margin-bottom: 20px;
  }
}

@media (min-width: 601px) and (max-width: 1024px) {
  /* כללים לטאבלט */
}

@media (min-width: 1025px) {
  /* כללים למחשב שולחני */
}
```

### **6. Transitions & Animations**
```css
.box {
  background-color: blue;
  transition: background-color 0.3s ease;
}

.box:hover {
  background-color: red;
}
```

```css
@keyframes slide {
  0% {
    left: 0;
  }
  100% {
    left: 100px;
  }
}

.box {
  animation: slide 2s infinite;
}
```

### **7. Shadow (צל)**
```css
div {
  box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.3);
  /* offset-x, offset-y, blur-radius, color */
}

text {
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}
```

### **8. Opacity (שקיפות)**
```css
div {
  opacity: 0.5;  /* 0 = שקוף לחלוטין, 1 = אטום לחלוטין */
}
```

---

## משאבים שימושיים

- 🎨 **צבעים:** [colorpicker.com](https://colorpicker.com)
- 📝 **גופנים:** [Google Fonts](https://fonts.google.com)
- 📚 **תיעוד:** [MDN Web Docs - CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- 🎮 **משחקים ללמידה:** [Flexbox Froggy](https://flexboxfroggy.com)
- 🏰 **Grid:** [CSS Grid Garden](https://cssgridgarden.com)

---

## סיכום

1. **CSS היא שפה לעיצוב** - היא משנה את המראה של HTML
2. **סלקטורים בוחרים אלמנטים** - `.class`, `#id`, `p`
3. **Box Model** - כל אלמנט הוא קופסה (margin, border, padding, content)
4. **Flexbox & Grid** - הדרכים המודרניות לעצב פריסות
5. **תרגול הוא המפתח** - כתוב CSS וראה את התוצאות!

**המשך בהצלחה! 🚀**
