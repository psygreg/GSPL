# Gregory Software Public License

A custom source-available copyleft license adapted from GPL-2.0 principles. It explicitly states it is not an open source license and does not meet the OSI Open Source Definition because it restricts AI/LLM training use. It is not the GNU GPL and is not affiliated with or endorsed by the FSF.
- Attribution: Copyright (C) 2026 Gregory Software; License Steward: Gregory Software — https://github.com/psygreg/GSPL.
- Core bargain: Broad rights to copy, modify, and redistribute the covered Program, subject to copyleft obligations and the AI/LLM training conditions in Section 11.

### 1. Copyleft rules (Sections 1–10)
- Verbatim source distribution (Section 1): You may distribute unmodified Source Code if copyright/warranty notices and License notices stay intact and recipients receive a copy of the License. You may charge a transfer fee or offer warranty for a fee.
- Modified versions (Section 2): You may modify and distribute modified versions if you mark changed files and dates, license the modified work as a whole under GSPL at no charge, and include the required interactive notice where applicable. Identifiable independent parts remain separate.
- Object code / executables (Section 3): You must also provide the complete corresponding machine-readable Source Code (or a valid three-year written offer, or the permitted noncommercial offer-information alternative).
- Scope and acceptance (Sections 4–5): Copying, modifying, sublicensing, distributing, or using the Program for AI/LLM Training is prohibited except as expressly allowed. Breach is void and automatically terminates your rights. Modifying, distributing, or using the Program for training indicates acceptance of the License.
- Recipients (Section 6): Each recipient automatically receives the same license from the original licensor. You cannot impose further restrictions and are not responsible for enforcing third-party compliance.
- Patents and geographic limits (Sections 7–8): If conflicting patent or other obligations prevent compliance, you may not distribute the Program; patent rights must be available royalty-free for all. Geographic distribution limits may be added where patents or restricted interfaces require them.
- New versions (Section 9): The License Steward may publish new versions; earlier versions remain usable as described above.
- Exceptions (Section 10): The copyright holder may grant written exceptions or separate agreements, including different AI/LLM training terms. Otherwise, the License governs.

### 2. AI/LLM training conditions (Section 11) — the defining restriction
- What counts as training: A broad definition covering use of the Program or a Modified Version as training, fine-tuning, alignment/preference, or evaluation data, distillation material, or synthetic training-data input to develop, pre-train, fine-tune, instruction-tune, align, distill, or improve any AI/ML model—including LLMs, code-generation models, multimodal models, and neural networks.
- Open-weights-only rule (11(a)): Training on GSPL code is permitted only if the resulting Trained Model is released as an Open-Weights Model. Training while keeping weights closed, proprietary, confidential, or delayed is prohibited.
- What qualifies as Open-Weights (Section 0): The Model Weights, architecture, configuration, tokenizer, and inference code must be publicly available at no charge (or at no more than reasonable distribution cost) under GSPL or another license allowing anyone to use, copy, study, modify, and redistribute the weights and model for any purpose including commercial use, subject only to reasonable attribution, notice, or share-alike requirements. API-only access or withheld/delayed weights do not qualify.
- Release timing (11(b)): The weights must be publicly released together with the Trained Model at first distribution, publication, or availability to any third party (including via a hosted service or API)—and no later than the model itself. Delaying weights while releasing the model or a service is not allowed.
- Release contents (11(c)): The release must include all weights plus the architecture, configuration, tokenizer, and inference code needed to run, study, modify, and redistribute the model. Weights may be under GSPL or another qualifying open-weights license.
- No circumvention (11(d)): You may not do indirectly—through a third party, affiliate, contractor, intermediary, or synthetic-data pipeline—what Section 11 forbids directly.
- Non-compliance (11(e)): Non-compliant training is outside the License and automatically terminates rights. The copyright holder may reinstate rights only in writing. Compliant recipients keep their rights.
- Outputs and data (11(f)): Training data and model documentation are not generally required to be released under GSPL, and model outputs are not generally required to be GSPL-licensed, unless outputs themselves contain or are derived from the Program in an infringing way. The weights/inference-code release rule still applies.
- Notice (11(g)): When you distribute or make a Trained Model available, you must include a prominent notice that it was trained on GSPL-licensed code and that its weights were released under Section 11, with a copy of the License.

### 3. Warranty and liability (Sections 12–13)
- The Program is licensed free of charge and provided “as is,” without implied warranties of merchantability or fitness to the extent permitted by law.
- Liability for damages (general, special, incidental, consequential, data loss, and similar) is excluded unless applicable law requires otherwise or agreed in writing. Some jurisdictions may limit these exclusions.

### 4. Applying the License
- The “How to Apply” appendix includes sample source-file and interactive notices.
- It uses 2026 / Gregory Software as an example and instructs adopters to replace those details with their own copyright year and holder. The canonical license URL is https://github.com/psygreg/GSPL.
- Include the full License in a LICENSE or COPYING file and retain notices in source files.
