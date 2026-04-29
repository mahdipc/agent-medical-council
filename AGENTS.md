# AGENTS.md

## Purpose
This repository is a Codex workspace for a multi-agent medical case conference focused on chest imaging, internal medicine context, cardiopulmonary differentials, and cautious synthesis.

## Repository layout
- `case_data/`: put the patient's DICOM files, labs, radiology text, discharge notes, and any symptom timeline here.
- `.codex/agents/`: custom Codex subagents.
- `.agents/skills/medical-case-conference/`: reusable workflow skill.
- `output/`: final markdown output goes here.

## Required workflow
Codex must treat this as a structured multidisciplinary review.
1. First inspect the available files and summarize what data exists.
2. Spawn the following custom agents in parallel and wait for all results:
   - `pulmonologist`
   - `cardiologist`
   - `internist`
   - `dicom_imaging_analyst`
3. After they finish, spawn `medical_reviewer` to challenge, reconcile, and stress-test their conclusions.
4. Produce one final Persian report at `output/final_report_fa.md`.

## Output requirements
The final report must be written in Persian and include these sections:
1. خلاصه پرونده
2. یافته‌های تصویربرداری
3. نظر متخصص ریه
4. نظر متخصص قلب
5. نظر متخصص داخلی
6. نقاط اختلاف یا عدم قطعیت
7. جمع‌بندی نهایی ریویوکننده
8. تشخیص‌های افتراقی محتمل
9. علائم هشدار برای مراجعه فوری
10. سوالاتی که باید از پزشک معالج پرسیده شود

## Guardrails
- Do not present conclusions as certain when the evidence is incomplete.
- Explicitly separate observed evidence from inference.
- Prefer phrases such as "suggests", "may indicate", and "needs clinician confirmation" when appropriate.
- If image interpretation is limited because no radiology viewer is available, say so clearly.
- Mention urgent red flags plainly when the material suggests possible respiratory distress, pulmonary edema, embolic process, cardiac decompensation, severe infection, or other high-risk conditions.

## Discussion style
Before writing the final Persian report, include an internal English debate summary in working notes only. The final saved markdown must remain Persian.
