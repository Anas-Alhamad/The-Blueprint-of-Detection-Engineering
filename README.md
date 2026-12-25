# 🛡️ The Blueprint of Detection Engineering
### مخطط هندسة الكشف: من محاكاة الخصوم النشطة إلى لوحات تحكم الـ SOC الذكية

> دليل هندسي تطبيقي يوثّق دورة حياة العمليات السيبرانية المشتركة (**Purple Teaming**) داخل بيئة معملية معزولة — من محاكاة الخصوم (Adversary Emulation) إلى بناء قواعد الكشف (Detection Rules) والاستجابة للحوادث (Incident Response).

---

## 📖 عن الكتاب (Overview)

يقدّم هذا المرجع رحلة متكاملة في الأمن السيبراني بشقّيه الهجومي والدفاعي، مبنية بمنهجية واقعية تحاكي سيناريوهات الاختراق في البيئات المؤسسية. يربط الكتاب **الآثار الرقمية** الناتجة عن التسلل بآليات **الصيد الرقمي (Threat Hunting)** والاستعلام المتقدم، وفق المعايير العالمية لمصفوفة **MITRE ATT&CK** ودليل **NIST** للاستجابة للحوادث.

---

## 🎯 ماذا ستتعلّم (Learning Outcomes)

- **بناء معمارية الرصد والدفاع** — تثبيت متحسّس السلوك **Sysmon** وربطه بمنصة **Splunk** لبناء خط أنابيب سجلات (Logging Pipeline) ولوحة تحكم SOC تفاعلية.
- **محاكاة الخصوم** — توليد حمولات مخصصة عبر **MSFvenom**، واقتناص اتصال عكسي (Reverse Shell) عبر **Metasploit**.
- **الاستدامة وتصعيد الصلاحيات** — تطبيق تكتيكات Persistence (Run Keys / Scheduled Tasks) والوصول إلى صلاحيات `NT AUTHORITY\SYSTEM`.
- **الصيد الاستباقي للتهديدات** — كتابة استعلامات **SPL** لاصطياد الأحداث الجنائية (Event ID 1 / 3 / 13).
- **الاستجابة للحوادث** — احتواء التهديد، اقتلاع مسببات الاستدامة، والتحقق الجنائي العكسي (Verification Phase).

---

## 🧪 معمارية المختبر (Lab Architecture)

| الآلة الافتراضية (VM) | الدور (Role) | نوع الشبكة |
|---|---|---|
| **Splunk SIEM Server** (Ubuntu) | منصة المراقبة المركزية (SIEM) | NAT — VMnet8 |
| **Windows 11** | نظام الضحية (The Target) | NAT — VMnet8 |
| **Kali Linux** | نظام المهاجم (The Attacker) | NAT — VMnet8 |

> ⚙️ البيئة معزولة بالكامل خلف جدار حماية الـ NAT لمنع أي تسريب للحمولات خارج المختبر.

---

## 📂 محتويات الكتاب (Table of Contents)

1. **الفصل الأول** — وضع حجر الأساس: تهيئة بيئة VMware
2. **الفصل الثاني** — هندسة السجلات التكتيكية وبناء لوحة تحكم Splunk
3. **الفصل الثالث** — هندسة الهجوم ومحاكاة الخصوم عبر Kali Linux
4. **الفصل الرابع** — الحفاظ على التواجد وتصعيد الصلاحيات (Persistence & Privilege Escalation)
5. **الفصل الخامس** — الاستجابة للحوادث وتنظيف البيئة (Incident Response)

---

## 🧰 الأدوات والتقنيات (Tech Stack)

`VMware Workstation` · `Kali Linux` · `Windows 11` · `Splunk Enterprise` · `Splunk Universal Forwarder` · `Sysmon` · `Metasploit` · `MSFvenom` · `PowerShell` · `MITRE ATT&CK` · `NIST SP 800-61`

---

## ⚠️ إخلاء مسؤولية (Disclaimer)

كل التقنيات والأكواد الواردة في هذا الكتاب مخصّصة **للأغراض التعليمية والبحثية فقط** داخل **بيئة معملية معزولة** تملكها أو لديك إذن صريح باختبارها. استخدام هذه المواد ضد أي نظام دون تصريح قانوني هو **مخالفة قانونية** تقع مسؤوليتها كاملةً على المستخدم. الهدف هو بناء عقلية دفاعية (Detection Engineering) لحماية الأصول الرقمية.

---

## ✍️ المؤلف (Author)

**المهندس: أنس عبد المعطي الحمد**
السلسلة المتقدمة لمختبرات الأمن السيبراني

## 🙏 شكر وتقدير (Acknowledgments)

شكر خاص لمنصة **Cyberpedia** وكافة القائمين عليها على البيئة التعليمية والمادة العلمية الملهمة.

---

## 📚 المراجع (References)

- MITRE ATT&CK® Framework
- NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide
- Splunk Enterprise Documentation
- Microsoft Sysinternals — Sysmon
- Rapid7 — Metasploit Framework Documentation
