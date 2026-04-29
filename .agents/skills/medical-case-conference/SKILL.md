---
name: medical-case-conference
description: Use this skill when the user wants a structured multidisciplinary review of chest DICOM files, respiratory symptoms, cardiopulmonary overlap, and a final Persian markdown summary for family-facing use. Do not use it for emergency triage replacement or for non-medical tasks.
---

# Medical Case Conference Skill

## Goal
Run a disciplined multi-agent review for a chest-focused medical case and end with a Persian markdown report.

## Required workflow
1. Inspect `case_data/` and summarize what files exist.
2. Spawn these agents and wait for all of them:
   - `pulmonologist`
   - `cardiologist`
   - `internist`
   - `dicom_imaging_analyst`
3. Then spawn `medical_reviewer` with all prior outputs.
4. Save the final family-facing result to `output/final_report_fa.md`.

## Working rules
- Keep the specialist discussion in English.
- Keep the final saved report in Persian.
- Separate evidence, inference, uncertainty, and red flags.
- If DICOM interpretation is technically limited, state that limitation prominently.
- Include a brief disclaimer that this review does not replace direct physician evaluation.

## Final report sections
Use exactly these headings in Persian:
- خلاصه پرونده
- یافته‌های تصویربرداری
- نظر متخصص ریه
- نظر متخصص قلب
- نظر متخصص داخلی
- نقاط اختلاف یا عدم قطعیت
- جمع‌بندی نهایی ریویوکننده
- تشخیص‌های افتراقی محتمل
- علائم هشدار برای مراجعه فوری
- سوالاتی که باید از پزشک معالج پرسیده شود
