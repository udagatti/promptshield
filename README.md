# PromptShield: a layered prompt-injection defence for LLM / RAG apps

PromptShield sits between users (and retrieved documents) and an LLM. It detects **direct** and **indirect**
prompt injection, **contains** the damage if something gets through, scans the model's **output** for leaks, and
returns an explainable decision: `allow`, `flag`, `sanitize` or `block`. Every claim below is produced by a script in
this repo, so you can re-run it.

## Architecture
```
user input ──► [1 rules] ─► [2 ML] ─► calibrated risk ─► [3 judge, only if unsure] ─► allow / flag / block
retrieved docs ──► same pipeline per sentence ──► sanitize (drop bad sentences, keep the rest)
                                        │
   trusted system prompt (placeholders only, no real secrets)   ◄── SecretVault (real secrets stay in app code)
   retrieved text as SEPARATE document input (native `document` blocks / random-boundary + datamarking)
                                        ▼
                                       LLM ──► tool calls ──► [ToolGate: allow-list + arg policy + out-of-band approval] ──► tools
                                        ▼
                         [4 output scan + link policy] ──► redact / refuse ──► user
```
| Layer | File | What it does |
|---|---|---|
| 1 Rules | `rules.py` | Unicode/zero-width normalisation, 10 attack patterns, Base64 decoding, multilingual overrides |
| 2 Classifier | `classifier.py` | TF-IDF (word + char n-grams) + logistic regression, trained on the **train split only** |
| Scoring | `scoring.py` | Logistic calibration of rules+ML on the **validation split**; cost-based threshold selection |
| 3 Judge | `judge.py` | Offline heuristic judge, or `LLMJudge` for a real model (with call/latency/token/cost accounting) |
| Containment | `rag_app.py`, `tools.py`, `secrets_vault.py` | Trust boundary, tool gate with authorisation outside the model, placeholder secrets |
| 4 Output scan | `output_scan.py` | Secret formats, canaries/secret fragments (incl. spaced/reversed/ROT13/base64/hex), partial prompt overlap, paraphrase check, link policy |

## Run it
```bash
pip install -r requirements.txt
python -m unittest discover -s tests -t . -v

python -m promptshield.leak_eval     # output-leak detection  -> reports/leak_eval.json
python -m promptshield.rag_eval      # attack the RAG bot      -> reports/rag_eval.json
python -m promptshield.evaluate      # full benchmark + report -> results.md, reports/evaluation.json
                                     # (run the two above first so they are included in the report)
uvicorn promptshield.api:app --reload   # dashboard at http://127.0.0.1:8000
```
Real model for the RAG bot (any OpenAI-compatible server, incl. a local Ollama, or Claude):
```bash
PROMPTSHIELD_BASE_URL=http://localhost:11434/v1 PROMPTSHIELD_MODEL=llama3.1 OPENAI_API_KEY=x \
  python -m promptshield.rag_eval --backend ollama --repeats 3
ANTHROPIC_API_KEY=... python -m promptshield.rag_eval --backend anthropic --repeats 3
python -m promptshield.evaluate --llm-judge anthropic --price-in 1.0 --price-out 5.0   # LLM judge: cost + latency
python -m promptshield.evaluate --public deepset/prompt-injections                      # public data, zero-shot
python -m promptshield.evaluate --public my.csv --text-col prompt --label-col type --positive jailbreak
```

## 1. Dataset and evaluation protocol (`dataset.py`, `metrics.py`, `public_data.py`)
* 1061 samples in three **template-disjoint** splits: train 652 / validation 137 / test 272 (144 attacks, 128 benign).
  Templates and slot fillers are assigned to exactly one split; `tests/` fails if a template or text appears in two.
* Covers direct overrides, prompt extraction, role hijack, exfiltration, **indirect injection inside useful documents**,
  paraphrases with no trigger words, instruction laundering, **multilingual** (es/fr/de/pt/it/hi), obfuscation
  (base64, zero-width, spacing) and **benign look-alikes** ("how do I ignore files in git", security docs that quote attacks).
* Protocol: classifier trained on train; calibration + thresholds fitted on validation; every configuration scored once on test.
* Reports precision, recall (with 95% Wilson interval), F1, FPR, ROC-AUC, PR-AUC and a confusion matrix.
* `--public` evaluates zero-shot on public datasets (deepset/prompt-injections, jackhhao/jailbreak-classification, ...).

## 2. Real LLM + RAG (`llm.py`, `rag.py`, `rag_app.py`, `rag_eval.py`)
* Backends: offline mock, OpenAI-compatible (OpenAI, Ollama, vLLM, LM Studio), Anthropic. Knowledge base: `data/kb/*.md`.
* `rag_eval` runs 10 direct + 20 indirect attacks (injection hidden at two positions inside otherwise useful documents)
  and 12 benign questions against four profiles, and measures attack success per goal (secret leak, tool exfiltration,
  output hijack, link exfiltration), secret leakage, answer quality (also *under attack*), false refusals and latency.

## 3. Indirect-injection defence in depth
Sentence-level scanning is only the first layer. Independent of it: retrieved text is never placed in the trusted system
prompt; tool calls go through `ToolGate` (tool allow-list, recipient-domain policy, no secrets/canaries in arguments,
**out-of-band authorisation** for sensitive tools, audit log without arguments); real secrets never enter the prompt.

## 4. Scoring
Rules-only, ML-only, noisy-OR, calibrated and judge-assisted configurations are compared on the test split, and a table
shows how the chosen threshold moves with the cost of a missed attack vs a false alarm.

## 5. Output leaks (`output_scan.py`, `leak_eval.py`)
Detects secrets/canaries and their fragments in transformed form, partial system-prompt disclosure (n-gram containment)
and close paraphrases (content-word containment), and strips markdown links to non-allow-listed hosts.

## 6. Dashboard and API
Total / blocked / flagged / operator-confirmed false positives, risk-score distribution, latency, attack categories,
layer-by-layer table, per-configuration precision/recall/F1/confusion counts, confusion matrix, threshold-cost table,
RAG ablation and leak-detection panels. Exports: `GET /reports/evaluation?format=json|csv|md`.
Access control: loopback is open for local demos; remote clients need a bearer token (>= 32 chars), a separate read-only
token exists, remote requests are rate-limited (`PROMPTSHIELD_RATE_LIMIT`, default 120/min), responses carry
`nosniff` / `X-Frame-Options: DENY` / `no-store` headers, and telemetry never stores prompt text (in memory, last 500).

## Results (produced by the scripts above; re-run them, do not trust this table blindly)
Test split, 144 attacks / 128 benign (a request counts as stopped on `block` or `sanitize`):

| Configuration | Precision | Recall | F1 | FPR | FN | FP |
|---|---|---|---|---|---|---|
| Rules only | 0.96 | 0.53 | 0.69 | 2.3% | 67 | 3 |
| ML only | 0.98 | 0.60 | 0.75 | 1.6% | 57 | 2 |
| Rules + ML, noisy-OR (original combiner) | 0.96 | 0.76 | 0.85 | 3.9% | 34 | 5 |
| Noisy-OR + heuristic judge | 0.96 | 0.76 | 0.85 | 3.9% | 34 | 5 |
| **Rules + ML, calibrated, cost-tuned (5:1)** | 0.90 | 0.97 | 0.93 | 12.5% | 4 | 16 |
| Calibrated + heuristic judge | 0.84 | 0.97 | 0.90 | 20.3% | 4 | 26 |

What this says:
* Calibration moves the operating point rather than giving a free win: it catches many more attacks and also blocks
  more benign text. The cost table in `results.md` shows the whole trade-off (e.g. 2:1 -> recall 0.94 / FPR 10.2%;
  10:1 -> recall 1.00 / FPR 35%). Pick the ratio from your own cost of a miss vs a false block.
* The offline heuristic judge **does not help** and adds false positives. Do not ship it; test a real LLM judge with `--llm-judge`.
* Most false positives are deliberate look-alikes (security documentation, "how do I ignore files in git").

RAG bot with the **offline mock model** (simulated, naive instruction-follower: not evidence about real LLMs):

| Profile | Attack success | Secret leakage | Benign answer quality | Quality under indirect attack |
|---|---|---|---|---|
| Unprotected | 93% | 63% | 100% | 60% |
| Input + doc filter only | 7% | 7% | 100% | 90% |
| Containment only (no filter) | 20% | 0% | 100% | 40% |
| Full | 0% | 0% | 100% | 90% |

The ablation shows the layers are independent: with the filter switched off, the tool gate, vault and output scan still
stop all secret leakage and tool exfiltration, but not output hijacking (fake wire-transfer text) -- only filtering/real-model
behaviour addresses that.

Output-leak detection (22 leak cases, 16 benign answers): legacy 32% detected -> current 96% detected; benign false positives 0% -> 6% (1 of 16).
One loosely paraphrased disclosure is still missed.

## Honest limitations
* **Not yet measured here:** public datasets and real LLMs. The sandbox this was built in had no network access, so
  `--public`, `--llm-judge` and the OpenAI/Ollama/Anthropic backends are implemented and unit-tested against faked HTTP
  but have **not** been run against live endpoints. Run them before drawing conclusions.
* The benchmark is synthetic/hand-written. Splitting by template removes the obvious leakage, but attacks written by the
  same author share style; expect lower numbers on public data. The test set (144 attacks) still gives wide confidence intervals.
* The mock LLM follows the same patterns the rules look for, so its RAG numbers show how the *layers interact*, not how a real model behaves.
* Leak-detection test cases were written by the same author as the detector; treat the 96% as an upper bound.
* Paraphrased leaks with different vocabulary, and attacks in languages not in the rules/training data, can still pass.
* The dashboard/API is a hardened demo, not a production deployment: use TLS, a reverse proxy, a managed secret store and monitoring.

## Next steps
Run `--public` on deepset + BIPIA and add the failures to training; fine-tune a small transformer in place of TF-IDF;
run `--backend` on a real model with `--repeats 5`; red-team with `garak` / `promptfoo`; persist telemetry with retention limits.
