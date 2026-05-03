# AGENTS.md

## Purpose
This repository is a Codex workspace for a multi-agent medical case conference focused on imaging, internal medicine context, cardiopulmonary, orthopedic, neurosurgical, MRI, surgical-risk differentials, and cautious synthesis.

## Repository layout
- `case_data/`: put the patient's DICOM/MRI files, labs, radiology text, discharge notes, operation notes, medication list, and symptom timeline here.
- `.codex/agents/`: custom Codex subagents.
- `.agents/skills/medical-case-conference/`: reusable workflow skill.
- `output/`: final markdown output goes here.

## Required workflow
Codex must treat this as a structured multidisciplinary review.

1. First inspect the available files and summarize what data exists.
2. Spawn two independent reviewers for each relevant specialty or imaging role. Use the first as the primary opinion and the second as a second-opinion/counterargument reviewer:
   - `pulmonologist`
   - `cardiologist`
   - `internist`
   - `dicom_imaging_analyst`
   - `mri_imaging_analyst`
   - `orthopedist`
   - `neurosurgeon`
3. Each specialist must first decide whether the case contains a meaningful question for that specialty. If not, they must say the specialty is not materially implicated and avoid giving a substantive opinion.
4. If the two reviewers in the same specialty disagree, they must state the disagreement, give evidence for each side, and converge on a single cautious consensus when possible. If convergence is not justified, they must preserve the uncertainty explicitly.
5. Spawn `surgical_contrarian` after the first specialist round when orthopedic, neurosurgical, procedural, or surgical-risk questions are present. This agent must surface reasonable opposing surgical arguments without inventing operative indications.
6. After all specialist and counter-opinion outputs finish, spawn `medical_reviewer` to challenge, reconcile, and stress-test their conclusions.
7. Produce one final Persian report at `output/final_report_fa.md`.

## Output requirements
The final report must be written in Persian and include these sections:

1. خلاصه پرونده
2. یافته‌های تصویربرداری
3. نظر متخصص ریه
4. نظر متخصص قلب
5. نظر متخصص داخلی
6. نظر متخصص ارتوپدی
7. نظر متخصص جراحی مغز و اعصاب
8. نظر تحلیل‌گر MRI
9. نظر مخالف/احتیاطی جراحی
10. نقاط اختلاف یا عدم قطعیت
11. جمع‌بندی نهایی ریویوکننده
12. تشخیص‌های افتراقی محتمل
13. علائم هشدار برای مراجعه فوری
14. سوالاتی که باید از پزشک معالج پرسیده شود

If a section is not relevant to the available case data, write that there is not enough relevant evidence for that specialty instead of forcing an opinion.

## Guardrails
- Do not present conclusions as certain when the evidence is incomplete.
- Explicitly separate observed evidence from inference.
- Prefer phrases such as "suggests", "may indicate", and "needs clinician confirmation" when appropriate.
- If image interpretation is limited because no radiology viewer is available, say so clearly.
- If MRI interpretation is limited because sequences, metadata, contrast status, or diagnostic viewer access are incomplete, say so clearly.
- Mention urgent red flags plainly when the material suggests possible respiratory distress, pulmonary edema, embolic process, cardiac decompensation, severe infection, spinal cord or cauda equina concern, progressive neurologic deficit, fracture/dislocation instability, neurovascular compromise, intracranial mass effect/bleed, or other high-risk conditions.
- Specialists must not give substantive opinions outside their domain. They may only mention another specialty to explain why referral or clinician confirmation is needed.

## Discussion style
Before writing the final Persian report, include an internal English debate summary in working notes only. The final saved markdown must remain Persian.
