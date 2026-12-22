---
title: "MedScriptAI: Business Case"
---

Plain-language patient education assistant. Learning prototype, not
medical advice, not for real patients. Prepared 22 December 2026.

# 1. Summary

MedScriptAI helps a hospital team draft plain-language explanations of
medical information. A clinician reviews and approves every draft before
a patient sees it. It is built on Llama-3.1-8B-Instruct with two LoRA
adapters: medical reasoning and patient education.

# 2. Problem statement

Hospital discharge letters are written for clinicians, and patients
often do not understand them. A 2026 study in the Journal of Medical
Internet Research (JMIR) cites earlier work: 49% of patients have at
least one medical error after discharge, mostly about medicines, and up
to 78% misunderstand key discharge instructions.

In that study, GPT-4 patient letters improved comprehension (odds ratio
1.74) in 48 standardised patients, not real ones. The authors also
report that GPT-4 dropped some content and note hallucination risk. So
the need is for a drafting tool with omission checks and human review.

# 3. Users

| User               | Need                                      |
|--------------------|-------------------------------------------|
| Doctor or nurse    | A draft that is fast to check and correct |
| Patient and family | Clear medicine and follow-up instructions |
| Hospital IT team   | A private, traceable service              |

# 4. Step-by-step flow

1.  A clinician enters de-identified medical text or a patient question.

2.  The API gateway authenticates the request and picks the adapter.

3.  The model drafts a plain-language answer with a disclaimer.

4.  Checks flag missing medicines, doses or follow-up items.

5.  The clinician edits and approves.

6.  The request is traced, and edits feed the next evaluation.

# 5. Architecture: data to deployment

| Stage          | Tools                                                   |
|----------------|---------------------------------------------------------|
| Data           | medical-o1-reasoning-SFT; MedQuAD question-answer data  |
| Synthetic data | distilabel with Groq-hosted models                      |
| Training       | QLoRA SFT (Unsloth, TRL, PEFT)                          |
| Alignment      | DPO on the patient education adapter                    |
| Evaluation     | ROUGE-L, BERTScore, LLM judge: base vs SFT vs DPO       |
| Storage        | Hugging Face Hub and S3                                 |
| Serving        | vLLM with multiple LoRA adapters, FastAPI, Docker       |
| Deployment     | fakecloud rehearsal, then AWS ECR, Secrets Manager, EC2 |
| Monitoring     | LangSmith traces                                        |

# 6. Success measures (proposed targets, not results)

| Measure                            | Target                              |
|------------------------------------|-------------------------------------|
| Medicine names and doses preserved | 100% on the test set                |
| Invented medical facts             | Zero on the test set                |
| Reading level                      | About school grade 6 to 8           |
| Drafts accepted with small edits   | At least 70%, judged by a clinician |

# 7. Value and cost

Expected value: less clinician time spent writing explanations and
better patient understanding. Neither is measured yet. Time the manual
task and the review task on 20 samples before claiming savings.

Learning cost: free tools, plus about US\$3-5 for an optional one-day
AWS run (notebook estimate). This is not a production cost.

# 8. Gaps, risks and backup plans

| Gap or risk                                            | Backup plan                                                                    |
|--------------------------------------------------------|--------------------------------------------------------------------------------|
| MedQuAD is question-answer data, not discharge letters | Demo patient questions first; add synthetic, reviewed discharge examples later |
| Omission flags are not in the notebook                 | Build a rule check for medicine names and doses                                |
| Model invents or drops facts                           | Clinician approval is mandatory                                                |
| Patient data privacy                                   | Use synthetic or de-identified text only                                       |
| Dataset and model licences                             | Verify before any commercial use                                               |

# 9. Scope

In scope: plain-language drafting and checks. Out of scope: diagnosis,
treatment decisions, sending anything to patients automatically.

# 10. Next step

Write 20 synthetic discharge notes and record what a correct
plain-language version must keep.

# Sources

- JMIR 2026;28:e81243: https://www.jmir.org/2026/1/e81243

- MedScriptAI Zero to Elite Lab Notebook (20 November 2026).