<!-- discoverability-v1 -->
<div align="center">

<img src="assets/banner.svg" alt="Email Auth Guardian | حارس مصادقة البريد الإلكتروني" width="100%"/>

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-Open_Now-e11d2e?style=for-the-badge)](https://murtaza-omr.github.io/email-auth-guardian/)
[![GitHub Stars](https://img.shields.io/github/stars/Murtaza-omr/email-auth-guardian?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/email-auth-guardian/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Murtaza-omr/email-auth-guardian?style=for-the-badge)](https://github.com/Murtaza-omr/email-auth-guardian/commits)
[![Arabic / English](https://img.shields.io/badge/Arabic_%2F_English-bilingual-green?style=for-the-badge)](https://murtaza-omr.github.io/email-auth-guardian/)

### ▶️ [جرّبه الآن مباشرة | Try the Live Demo](https://murtaza-omr.github.io/email-auth-guardian/)

</div>

# حارس مصادقة البريد الإلكتروني | Email Auth Guardian

**المبرمج مرتضى · Programmer Mortada**

🔗 المعاينة الحية | Live preview: https://murtaza-omr.github.io/email-auth-guardian/ · المستودع | Repository: https://github.com/Murtaza-omr/email-auth-guardian

أداة أمن سيبراني دفاعية ثنائية اللغة (عربي RTL / إنجليزي LTR) من نوع أدوات فحص مصادقة البريد الشائعة في أمريكا وأوروبا (مثل MxToolbox وdmarcian) والنادر توفرها بالعربية. كل شيء حقيقي: الفحص يستعلم فعلياً من DNS العام، والتحليلات تُحسب من بيانات يدخلها المستخدم — لا بيانات وهمية ولا نتائج مكتوبة سلفاً.

A bilingual (Arabic RTL / English LTR) defensive cybersecurity tool in the style of US/European email-authentication checkers (MxToolbox, dmarcian), rarely available in Arabic. Everything is real: checks query public DNS live, and analyses are computed from data the user provides — no fake data, no canned results.

## الميزات | Features

- **لوحة تحكم بارزة** في صدارة الواجهة: مقياس نتيجة آخر فحص، مؤشرات (عدد الفحوصات، المتوسط، الترويسات، التقارير، الناجح/التحذيرات/المشاكل)، رسم بياني لنتائج الفحوصات المحفوظة، وسجل أحداث — كلها محسوبة من بياناتك الفعلية المحفوظة في متصفحك.
- **فحص نطاق حي عبر DNS-over-HTTPS (Cloudflare):** SPF (الآليات، عدد استعلامات DNS مقابل حد 10، آلية all)، DMARC (السياسة، pct، rua، sp)، DKIM بالمحدّد الذي تدخله (حجم المفتاح التقريبي، الإلغاء، وضع الاختبار)، MX، MTA-STS، BIMI، CAA — مع نتيجة /100 وتفسير كل ملاحظة. بدون محدّد DKIM لا يُخمَّن شيء ويُذكر ذلك صراحة.
- **تحليل ترويسات رسالة:** نتائج Authentication-Results (SPF/DKIM/DMARC)، سلسلة خوادم Received مع أزمنة التأخير المحسوبة، تطابق From/Reply-To/Return-Path، انتحال اسم العرض، لغة الضغط في الموضوع — ومؤشر خطر /100. الترويسات لا تغادر جهازك.
- **تحليل تقرير DMARC XML:** إجمالي الرسائل، نسب نجاح SPF/DKIM/المحاذاة، المرفوض/المعزول/الممرَّر، أهم عناوين IP مع رسم بياني وجدول السجلات. لصق أو رفع ملف.
- **منشئ سجلات DMARC وSPF** جاهزة للنسخ إلى DNS.
- **سجل محفوظ** في localStorage + تصدير تقرير JSON.
- **مساعد صابونة AI** (كرة حمراء بعينين تتبعان المؤشر/اللمس): يجيب محلياً عن أسئلة المشروع وبياناتك الحالية، والأسئلة العامة تُرسل إلى خادم صابونة دون أي مفتاح API منك، مع رسالة عدم توفر صادقة عند الفشل.
- تصميم زجاجي حديث، أيقونات SVG متحركة تفاعلية، أنيميشن خفيف يحترم تقليل الحركة، يعمل على الهاتف.

- **Prominent dashboard** up front: latest-score gauge, KPIs (checks, average, headers, reports, pass/warn/fail), a bar chart of saved scores, and an event log — all computed from your actual data stored in your browser.
- **Live domain check over DNS-over-HTTPS (Cloudflare):** SPF (mechanisms, DNS-lookup count vs the limit of 10, all mechanism), DMARC (policy, pct, rua, sp), DKIM with your selector (approx. key size, revocation, testing mode), MX, MTA-STS, BIMI, CAA — with a /100 score and an explanation of every finding. Without a DKIM selector nothing is guessed, and that is stated openly.
- **Email header analysis:** Authentication-Results (SPF/DKIM/DMARC), Received server chain with computed delays, From/Reply-To/Return-Path alignment, display-name spoofing, pressure language in the subject — and a /100 risk indicator. Headers never leave your device.
- **DMARC XML report analysis:** totals, SPF/DKIM/alignment pass rates, rejected/quarantined/passed counts, top sending IPs with chart and record table. Paste or upload.
- **DMARC & SPF record builder**, ready to copy into DNS.
- **Saved history** in localStorage + JSON report export.
- **Sabouna AI assistant** (red ball, eyes follow pointer/touch): answers project and your-data questions locally; general questions go to the Sabouna server with no API key from you, with an honest unavailable message on failure.
- Modern glass design, animated interactive SVG icons, lightweight animation respecting reduced motion, phone-friendly.

## طريقة الاستخدام | How to use

1. افتح رابط المعاينة. لوحة التحكم في الأعلى تعرض مؤشراتك الحقيقية (فارغة بصدق قبل أول فحص).
2. **فحص نطاق:** اكتب النطاق، وأضف محدّد DKIM إن عرفته (`google` لـ Google Workspace، `selector1` لـ Microsoft 365)، واضغط «افحص الآن».
3. **ترويسات رسالة:** انسخ الترويسات الخام من بريدك (Gmail: ⋮ ← إظهار الأصل) والصقها ثم «حلّل الترويسات». يوجد مثال تدريبي مُعلَّم بوضوح للتجربة.
4. **تقرير DMARC:** الصق XML أو ارفع الملف ثم «حلّل التقرير».
5. **منشئ السجلات:** اختر الإعدادات وانسخ السجل إلى DNS نطاقك، ثم تحقق بالفحص الحي بعد انتشار DNS.
6. تبويب «السجل» يعرض فحوصاتك المحفوظة، ومن لوحة التحكم يمكنك تصدير تقرير JSON أو مسح السجل كاملاً.
7. بدّل اللغة من زر English/العربية، واسأل صابونة AI من الكرة الحمراء.

1. Open the preview link. The dashboard on top shows your real indicators (honestly empty before the first check).
2. **Domain check:** type the domain, add the DKIM selector if known (`google` for Google Workspace, `selector1` for Microsoft 365), press "Check now".
3. **Headers:** copy raw headers from your mail (Gmail: ⋮ → Show original), paste, press "Analyze headers". A clearly labeled training example is included.
4. **DMARC report:** paste the XML or upload the file, press "Analyze report".
5. **Record builder:** pick settings, copy the record into your DNS, then verify with the live check after propagation.
6. The History tab shows your saved checks; from the dashboard you can export a JSON report or clear everything.
7. Switch language with the English/العربية button, and ask Sabouna AI via the red ball.

## ملاحظات صادقة | Honest notes

- الفحص الحي يعتمد على خدمة Cloudflare DNS-over-HTTPS العامة؛ عند تعذر الاتصال تظهر رسالة خطأ ولا تُختلق نتيجة.
- حجم مفتاح DKIM تقدير من طول المفتاح العام المنشور، لا قياس تشفيري كامل.
- الأمثلة التدريبية مُعلَّمة صراحة كأمثلة مصنّعة للتجربة، ولا تُقدَّم كبيانات حقيقية.
- أداة دفاعية فقط: سجلات عامة وبيانات يدخلها المستخدم؛ لا كلمات مرور، لا إرسال بريد، لا هجوم.

- Live checks use Cloudflare's public DNS-over-HTTPS; if it is unreachable an error is shown and no result is invented.
- DKIM key size is estimated from the published public-key length, not a full cryptographic measurement.
- Training examples are explicitly labeled as fabricated practice data, never presented as real.
- Defensive only: public records and user-provided data; no passwords, no sending mail, no offense.

## الاعتماد | Credit

المبرمج مرتضى · Programmer Mortada

---

## 🔎 كلمات بحث | Keywords

**English:** SPF DKIM DMARC checker, email authentication, email spoofing detection, DMARC report analyzer, DNS security, Arabic RTL, bilingual web app, real dashboard, Sabouna AI assistant, Programmer Mortada.

**بالعربي:** فحص SPF DKIM DMARC، مصادقة البريد، كشف انتحال البريد، تحليل تقارير DMARC، تطبيق ويب عربي إنجليزي، لوحة تحكم حقيقية، مساعد صابونة AI، المبرمج مرتضى.

**Topics:** `spf · dkim · dmarc · email-security · dns · cybersecurity · anti-spoofing · arabic`

