# سياسة الأمان والتحقق من النسخ الأصلية | Security & Verification Policy

## التحقق من أصالة ملفات APK الرسمية (Verify Authentic Releases)

لا تقم أبداً بتثبيت تطبيق **دهب TV** أو **مشغل دهب برو** إلا من المصادر الرسمية فقط:
1. صفحة الهبوط الرسمية الدائمة: `https://todaytodie2-collab.github.io/dahab-endpoint/`
2. قسم الإصدارات الرسمية (Releases) على هذا المستودع: `https://github.com/todaytodie2-collab/dahab-tv-official/releases`
3. كود تطبيق **Downloader** الرسمي لشاشات التلفاز: **`5259588`**

### بصمة شهادة التوقيع الرسمية الثابتة (APK Signing Certificate SHA-256)
```text
3277dcb4e9990cd5cd262070a5ebd55ba1dd9b6093596b6ac1c91690702722a6
```

### التحقق اليدوي من بصمة الملف عبر Windows PowerShell أو Linux/macOS:
```powershell
# Windows PowerShell
Get-FileHash .\Dahab_TV_v2.14.1.apk -Algorithm SHA256
```
```bash
# Linux / macOS
sha256sum Dahab_TV_v2.14.1.apk
```
قارن الناتج مع ملف `SHA256SUMS.txt` المرفق في كل إصدار رسمي على GitHub Releases.

## الإبلاغ عن ثغرة أمنية أو نسخة مزيفة
للتبليغ عن أي نسخة مقلّدة أو ملاحظة أمنية، افتح بلاغاً في قسم Issues بالمستودع الرسمي أو تواصل مع المالك عبر القنوات الرسمية المعلنة في صفحة الهبوط.
