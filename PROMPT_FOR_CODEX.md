Use the `medical-case-conference` skill and follow the repository AGENTS.md.

Task:
1. Inspect `case_data/` and list what material is available.
2. Spawn these agents in parallel and wait for all results:
   - pulmonologist
   - cardiologist
   - internist
   - dicom_imaging_analyst
3. Ask each agent to review the same case materials and produce a cautious evidence-based opinion.
4. Then spawn `medical_reviewer` to critique and reconcile the outputs.
5. Save one final Persian markdown report to `output/final_report_fa.md`.

Important constraints:
- The discussion between agents should be in English.
- The final saved report must be in Persian.
- Be explicit about uncertainty and technical limitations.
- Do not write as if this is a definitive diagnosis.
- If any high-risk red flags are present, state them clearly.
