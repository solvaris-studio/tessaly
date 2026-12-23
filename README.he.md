<h1 align="center">Tessaly</h1>

<p align="center" dir="rtl"><b>מנוע משחקים ויישומים בקוד פתוח, כתוב ב־Rust.</b></p>

<p align="center">
  <a href="docs/guide/README.md"><img src="https://img.shields.io/badge/Read-the_guide-DE7C3A?style=for-the-badge" alt="המדריך, באנגלית"></a>
  <a href="https://github.com/solvaris-studio/tessaly/releases/latest"><img src="https://img.shields.io/badge/Download-Editor_and_tools-3B82F6?style=for-the-badge" alt="הורדת העורך והכלים"></a>
  <a href="https://solvaris-studio.github.io/tessaly/"><img src="https://img.shields.io/badge/Website-tessaly-444444?style=for-the-badge" alt="האתר"></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>עברית</b></p>

<p align="center"><img src="site/images/atrium.webp" width="800" alt="Atrium, סצנת בדיקה שאפשר ללכת בה: אולם עמודים עם לפידים, דגלים וצללים"></p>

<div dir="rtl">

Tessaly נבנה לפרויקטים שגדלים: ממשחקים קטנים ויישומי תלת־ממד ועד הפקות גדולות. יש בו מנוע רינדור מודרני, עולם שבנוי סביב הנתונים וכלים אמיתיים, והוא מפותח בגלוי, כדי שכל אחד יוכל ללמוד ממנו, לשפר אותו ולהוציא איתו מוצרים.

</div>

<table>
  <tr>
    <td width="50%" dir="rtl"><img src="site/images/editor.webp" alt="העורך של Tessaly עם סצנה, ההיררכיה שלה והנכסים"><br><b>עורך</b> עם ביטול פעולות, מצב משחק וידיות הזזה, שבנוי על המנוע עצמו.</td>
    <td width="50%" dir="rtl"><img src="site/images/beacons-he.webp" alt="Beacons, משחק ההדגמה, בעברית"><br><b>Beacons</b>, משחק קטן ושלם שמגיע עם המנוע, ל־Windows, ‏Linux, ‏macOS ואנדרואיד.</td>
  </tr>
</table>

<div dir="rtl">

## מה עובד היום

| | |
|---|---|
| **רינדור** | ‏Vulkan ו־Direct3D 12: הצללה פיזיקלית, צללים מדורגים, תאורה באשכולות, טקסטורות דחוסות לכרטיס המסך, גרף רינדור |
| **עולם** | ‏ECS על מערכת משימות שמנצלת את כל הליבות |
| **פיזיקה** | ‏Jolt Physics |
| **לוגיקת משחק** | ‏Rust, וסקריפטים מבודדים ב־WebAssembly מכל שפה שמתקמפלת אליו |
| **עוד בחבילה** | שמע תלת־ממדי, אנימציה עם שלד, ממשק בתוך המשחק עם תמיכה בטקסט מימין לשמאל, טעינה מחדש תוך כדי ריצה |
| **הפצה** | תוכנת הרצה שאורזת משחקים שנבנו בעורך |

| פלטפורמה | המצב בגרסה 1.0.1 |
|---|---|
| ‏Windows, ‏Linux, אנדרואיד | מציג תמונה |
| ‏macOS | החלק של Metal נבנה בבדיקות האוטומטיות אבל עוד לא רץ על Mac |
| ‏iOS | נבנה עם התאמה לספריית הפיזיקה ומריץ אותה בסימולטור; עוד לא הציג תמונה בשום מקום |

מגרסה 1.0 ה־API הציבורי הולך לפי semantic versioning. ראו את [מפת הדרכים](docs/ROADMAP.md) ואת [יומן השינויים](CHANGELOG.md).

## איך מתחילים

- **להשתמש במנוע:** מוסיפים `tessaly = "1"` ל־`Cargo.toml` וממשיכים לפי [המדריך](docs/guide/README.md) (באנגלית).
- **להוריד את הכלים:** בכל [גרסה](https://github.com/solvaris-studio/tessaly/releases) יש תיקייה אחת עם העורך, תוכנת ההרצה ומכין הנכסים, ל־Windows, ל־Linux ול־macOS, וגם Beacons, משחק ההדגמה. לכל קובץ יש SHA-256 ואישור מקור. לתוכנות עוד אין חתימה דיגיטלית; ראו את [מדיניות החתימה](docs/CODE_SIGNING.md).
- **לנסות מהקוד:** צריך Rust, כרטיס מסך עם דרייבר Vulkan 1.3, ‏CMake 3.20 ומעלה ומהדר C++17.

</div>

```sh
cargo run --release -p tessaly_render --example atrium
cargo run -p tessaly_editor -- apps/editor/demo --open scenes/demo.scene.ron
```

<div dir="rtl">

כל הדוגמאות, העורך, אריזת משחק ומבנה הריפו מתוארים ב[דף באנגלית](README.md#try-it).

Tessaly נבנה בעזרת AI ונסקר בידי המפתח. בדיקות אוטומטיות בונות ובודקות כל שינוי לפני שהוא נכנס.

## תרומה לקוד

כל תרומה תתקבל בברכה. קודם קוראים את [CONTRIBUTING.md](CONTRIBUTING.md): לכל קומיט צריך שורת `Signed-off-by`, ושינוי גדול מתחיל כמסמך RFC.

## רישיון ופרטיות

[MIT](LICENSE-MIT) או [Apache-2.0](LICENSE-APACHE), לבחירתכם. התוכנות לא שולחות דבר ברשת ולא מבקשות הרשאות: [הודעת הפרטיות](PRIVACY.md#פרטיות).

</div>

<!-- solvaris-links:start -->

---

<p align="center" dir="rtl">
  <b>נוצר על ידי Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/he/projects/tessaly/">דף הפרויקט</a> · <a href="https://solvaris-website.pages.dev/he/">עוד אפליקציות, משחקים ותוספים</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center" dir="rtl">
  הפרויקט חינמי. אם הוא עוזר לכם, אפשר לתמוך בפיתוח שלו:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
