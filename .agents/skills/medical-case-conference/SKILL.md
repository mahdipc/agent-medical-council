---
name: medical-case-conference
description: Use this skill when the user wants a structured multidisciplinary review of medical case files, DICOM/MRI imaging, internal medicine context, cardiopulmonary, orthopedic, neurosurgical, surgical-risk differentials, and a final Persian markdown summary for family-facing use. Do not use it for emergency triage replacement or for non-medical tasks.
---

# Medical Case Conference Skill

## Goal
Run a disciplined multi-agent medical review and end with a Persian markdown report.

## Required workflow
1. Inspect `case_data/` and summarize what files exist.
2. Decide which specialties have a meaningful question based on the available evidence.
3. For each relevant specialty or imaging role, spawn two independent reviewers:
   - one primary reviewer
   - one second-opinion reviewer instructed to test the primary view, identify counterarguments, and converge on a cautious consensus when possible
4. Available specialty and imaging roles:
   - `pulmonologist`
   - `cardiologist`
   - `internist`
   - `dicom_imaging_analyst`
   - `mri_imaging_analyst`
   - `orthopedist`
   - `neurosurgeon`
5. If a specialty is not relevant, record that explicitly and do not force a medical opinion from that specialty.
6. When orthopedic, neurosurgical, procedural, or surgical-risk questions exist, spawn `surgical_contrarian` after the first specialist round to surface reasonable opposing surgical arguments.
7. Spawn `medical_reviewer` with all prior outputs. The reviewer must challenge unsupported claims, compare paired specialists, reconcile disagreements, and preserve uncertainty where needed.
8. Save the final family-facing result to `output/final_report_fa.md`.

## Working rules
- Keep the specialist discussion in English.
- Keep the final saved report in Persian.
- Separate evidence, inference, uncertainty, and red flags.
- Specialists must stay inside their domain. If the case does not involve their field, they must say so and avoid speculation.
- If two reviewers in the same specialty disagree, include the disagreement, the reasoning on both sides, and the final consensus or unresolved uncertainty.
- If DICOM interpretation is technically limited, state that limitation prominently.
- If MRI interpretation is technically limited, state whether the limitation is missing sequences, incomplete metadata, unavailable contrast information, no diagnostic viewer, or absent MRI files.
- Include a brief disclaimer that this review does not replace direct physician evaluation.

## Final report sections
Use exactly these headings in Persian:
- خلاصه پرونده
- یافته‌های تصویربرداری
- نظر متخصص ریه
- نظر متخصص قلب
- نظر متخصص داخلی
- نظر متخصص ارتوپدی
- نظر متخصص جراحی مغز و اعصاب
- نظر تحلیل‌گر MRI
- نظر مخالف/احتیاطی جراحی
- نقاط اختلاف یا عدم قطعیت
- جمع‌بندی نهایی ریویوکننده
- تشخیص‌های افتراقی محتمل
- علائم هشدار برای مراجعه فوری
- سوالاتی که باید از پزشک معالج پرسیده شود
