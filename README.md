# 🍳 Recipe Hub — Micro-services + React

אפליקציית ניהול מתכונים מלאה, בנויה כמיקרו-סרוויסים עם frontend ב-React.

```
                    ┌─────────────┐
  Browser  ───────► │  frontend   │  React + nginx        :3000
                    │  (React)    │
                    └──────┬──────┘
                           │  /api , /auth
                    ┌──────▼──────────┐
                    │ security-service│  JWT + שער כניסה     :8081
                    │   (gateway)     │
                    └──────┬──────────┘
                           │  X-User-Name / X-User-Role (פנימי)
                    ┌──────▼──────┐
                    │ jpa-service │  Users + Recipes CRUD   :8082 (פנימי בלבד)
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │ postgres-db │                         :5432
                    └─────────────┘
```

## צילומי מסך

| התחברות | רשימת המתכונים |
|:---:|:---:|
| ![מסך התחברות](docs/screenshots/login.png) | ![רשימת מתכונים](docs/screenshots/recipes-light.png) |
| **תצוגת מתכון + ייצוא PDF** | **מצב כהה** |
| ![תצוגת מתכון](docs/screenshots/recipe-detail.png) | ![מצב כהה](docs/screenshots/recipes-dark.png) |

## השירותים

| שירות | פורט | תפקיד |
|---|---|---|
| **frontend** | 3000 | אתר React (Vite). מתחבר, מציג מתכונים, יצירה/עריכה/מחיקה. nginx מגיש ומ-proxy ל-gateway. |
| **security-service** | 8081 | נקודת הכניסה היחידה. login → JWT, אימות JWT, ומעביר בקשות `/api/recipes` ל-jpa-service עם זהות המשתמש. אין DB. |
| **jpa-service** | 8082 (פנימי) | נתונים: `users` (אימות) ו-`recipes` (CRUD לפי בעלות). חשוף רק ברשת הפנימית. |
| **postgres-db** | 5432 | מסד הנתונים. |

## הרצה (הדרך המומלצת)

צריך ש-**Docker Desktop** ירוץ, ואז:

```bash
docker compose up --build
```

פותחים את האתר: **http://localhost:3000**

## משתמשי דמו (נזרעים אוטומטית)

| username | password | role |
|---|---|---|
| admin | admin123 | ADMIN |
| user  | user123  | USER |

כולם רואים את כל המתכונים (Recipe Hub משותף) ויכולים לדרג ולסמן מועדפים. **עריכה/מחיקה** מוגבלות לבעלים של המתכון או ל-ADMIN (ADMIN יכול לערוך/למחוק הכל).

## פיצ'רים

- 🔐 התחברות עם JWT אמיתי (סיסמה מאומתת מול hash BCrypt)
- 📝 **הרשמה** של משתמשים חדשים (`/auth/register`) עם התחברות אוטומטית מיד אחרי
- 👑 הרשאות לפי תפקיד: ADMIN רואה הכל, USER רק את שלו
- ✏️ יצירה / עריכה / מחיקה של מתכונים (רק לבעלים או ל-ADMIN)
- 🖼️ **תמונות למתכונים** (לפי URL) עם תצוגה מקדימה ו-fallback אם התמונה נשברת
- ❤️ **מועדפים** — סימון מתכונים אהובים + סינון "מועדפים בלבד"
- ⭐ **דירוג כוכבים** — כל משתמש מדרג 1–5, מוצג ממוצע + מספר דירוגים (upsert, לא כפילויות)
- 🌙 **מצב כהה (Dark mode)** — מתחלף ונשמר ב-localStorage
- 📊 **סטטיסטיקות** בכותרת (סה"כ מתכונים / שלי / מועדפים) + סינון "שלי בלבד"
- 👤 **פרופיל משתמש** עם אווטאר (אותיות ראשונות + צבע דטרמיניסטי) — סטטיסטיקות ורשימת המתכונים שלי
- 📄 **עימוד (pagination)** — 9 מתכונים לעמוד
- 🖨️ **הדפסה / ייצוא PDF** — כל מתכון ניתן להדפסה בתצוגה נקייה (Save as PDF מהדפדפן)
- 🔍 חיפוש חופשי + סינון לפי קטגוריה
- 🏷️ קטגוריות צבעוניות, זמן הכנה, התראות (toasts), מצבי טעינה
- 🔄 ניתוק אוטומטי כשהטוקן פג

## תזרים האימות (איך זה עובד מאחורי הקלעים)

1. המשתמש מתחבר ב-frontend → `POST /auth/login`.
2. `security-service` קורא פנימית ל-`jpa-service`: `GET /internal/users/{username}` ומקבל את ה-hash.
3. ה-`AuthenticationManager` משווה את הסיסמה מול ה-hash (BCrypt). הצלחה → מנפיק **JWT**.
4. כל בקשת `/api/recipes` מגיעה עם `Authorization: Bearer <token>`.
5. ה-gateway מאמת את הטוקן, ומעביר ל-`jpa-service` עם `X-User-Name` ו-`X-User-Role`.
6. `jpa-service` סומך על הכותרות (הוא נגיש רק פנימית) ומחיל את חוקי הבעלות.

## איכות ובדיקות

- ✅ **24 בדיקות אוטומטיות** (JUnit 5 + Mockito): jpa-service (19) — RecipeService, RatingService, FavoriteService, InternalUserService + טעינת context (H2); security-service (5) — JwtUtil + context.
- ✅ **ולידציה של קלט** (Jakarta Validation) — כותרת ריקה / דירוג מחוץ ל-1–5 מחזירים **400** עם הודעה ברורה.
- ✅ **Actuator** — `GET http://localhost:8081/actuator/health` (מחזיר `UP`).
- ✅ **CI** ב-GitHub Actions (`.github/workflows/ci.yml`) — בונה ובודק את שני השירותים + ה-frontend בכל push/PR.

הרצת הבדיקות מקומית:
```bash
cd jpa-service && ./mvnw clean test
cd security-service && ./mvnw clean test
```

## פיתוח מקומי (בלי דוקר)

צריך JDK 17. בשלושה טרמינלים:

```bash
# 1) Postgres (או הרצת jpa בפרופיל local עם H2)
cd jpa-service && ./mvnw spring-boot:run -Dspring-boot.run.profiles=local   # H2, פורט 8082

# 2) security-service
cd security-service && ./mvnw spring-boot:run                               # פורט 8081

# 3) frontend
cd frontend && npm install && npm run dev                                   # http://localhost:5173
```

(ב-Vite יש proxy שמעביר `/api` ו-`/auth` ל-8081, כך שאין צורך ב-CORS.)

## 👩‍💻 Author

Yehudit Pollock
[GitHub](https://github.com/yt314)
[Email](mailto:y556780305@gmail.com)
