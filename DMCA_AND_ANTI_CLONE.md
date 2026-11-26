# سياسة مكافحة الاستنساخ والإبلاغ القانوني | Anti-Clone & DMCA Enforcement Policy

**Copyright © 2026 Dahab TV (`todaytodie2-collab`). All Rights Reserved.**

---

## 1. حماية ضد الاستيلاء والاستنساخ (Anti-Clone & Anti-Tamper)

يعتمد مشروع **دهب TV** على منظومة حماية متعددة الطبقات:
1. **إغلاق الشيفرة المصدرية**: الكود المصدري للتطبيق والخادم محفوظ بالكامل في مستودع خاص (Private) وغير متاح للعامة.
2. **تشويش الكود المصنّف (R8 Full Obfuscation)**: جميع الحزم الرسمية مبنية مع تقليص وتشويش الكود لمنع الهندسة العكسية.
3. **التوقيع الرقمي الصارم + بوابة HMAC**: أي محاولة لإعادة توقيع التطبيق أو تغيير اسمه أو شعاره تُكتشف فوراً وتُرفض تلقائياً من بوابة الخادم (`HTTP 403`)، كما يتحقق نظام التحديث الهوائي (OTA) من بصمة `SHA-256` قبل التثبيت.
4. **إثبات الأسبقية الرقمي (OpenTimestamps `.ots`)**: محفوظ مع كل إصدار لإثبات تاريخ الإنشاء والملكية أمام أي جهة دولية.

---

## 2. قالب طلب إزالة رسمي عند سرقة أو تقليد التطبيق (DMCA / Counterfeit Takedown Template)

في حال قيام أي شخص برفع نسخة مسروقة أو مقلّدة من **دهب TV** أو **مشغل دهب برو** أو استخدام شعاراته أو فيديوهاته على **GitHub** أو **Google Play** أو **YouTube** أو **Telegram** أو أي موقع آخر، يُستخدم الإخطار الرسمي التالي مرفقاً بملف `DAHAB_TV_OWNERSHIP_PROOF_*.txt` وملف التوثيق الزمني `.ots`:

```text
Subject: Formal DMCA Copyright & Trademark Takedown Notice — Infringing Clone of "Dahab TV"

To Whom It May Concern (DMCA Designated Agent),

I am the exclusive owner and copyright holder of the proprietary closed-source Android
application "Dahab TV" (com.dahab.tv), its companion player "Dahab Player Pro"
(com.dahab.player), its 3D logos/icons, UI artwork, and promotional videos.

1. Infringing Material URL(s):
   [Insert infringing GitHub repo / APK mirror / Play Store / Video URL here]

2. Original Authorized Material:
   - Official Distribution Repository: https://github.com/todaytodie2-collab/dahab-tv-official
   - Official Signing Certificate SHA-256:
     3277dcb4e9990cd5cd262070a5ebd55ba1dd9b6093596b6ac1c91690702722a6
   - Cryptographic Ownership & Blockchain Timestamp Proof (.ots):
     Attached / Published in Official Repository (ownership_proof/)

3. Statement of Good Faith & Accuracy:
   I have a good faith belief that the disputed use is not authorized by the copyright
   owner, its agent, or the law. Under penalty of perjury, the information in this notice
   is accurate and I am the copyright owner authorized to act on behalf of the owner of
   the exclusive right that is allegedly infringed.

Signature: [Your Legal Full Name]
Date: [YYYY-MM-DD]
Contact: [Your Official Email]
```

### قنوات تقديم البلاغات الرسمية السريعة:
- **GitHub DMCA Takedown**: `https://support.github.com/contact/dmca-takedown`
- **Google Play Trademark/Copyright Removal**: `https://support.google.com/legal/troubleshooter/1114905`
- **YouTube Copyright Strike**: `https://studio.youtube.com` (Copyright -> New Removal Request)
- **Telegram DMCA**: `dmca@telegram.org`
