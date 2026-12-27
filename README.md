# Ahmed Smaili

**Bisha, Saudi Arabia** · **Computer Science & Engineering Track (Class of 2027)** · **[ahmed-smail.me](https://ahmed-smail.me)** · **[LinkedIn](https://www.linkedin.com/in/ahmedsmaili09)**

High school senior at King Abdullah High School (**99%** Year 1 / **97%** Year 2 CS & Engineering Track) and Tunisian citizen based in Saudi Arabia, with **432 verified national volunteering hours** and **5 hours** on NASA TESS Exoplanet Citizen Science. Translating formal coursework directly into practical Python software for applied machine learning, network anomaly detection, privacy-preserving analysis, reproducible model evaluation, local cryptography, and endpoint file-integrity monitoring.

---

## Core Engineering Systems

| System | Purpose | Core Architecture & Stack | Repository |
| :--- | :--- | :--- | :--- |
| **AegisMCP** | Offline network-flow triage, ML-based review prioritization, and privacy-preserving investigation | Python, PyQt6, scikit-learn (LR/RF/MLP), SQLite, MCP, Zeek, Privacy Gateway, ROC-AUC, Blind Review | [`AegisMCP`](https://github.com/ahmedfsmaili2009-cmd/AegisMCP) |
| **SecureVault-IEE** | Isolates and locks sensitive local directories to authorized hardware | Python, CustomTkinter, AES-256-GCM, Scrypt + HKDF, HMAC, HWID binding, multi-pass wipe | [`SecureVault-IEE`](https://github.com/ahmedfsmaili2009-cmd/SecureVault-IEE) |
| **Secure-Encryption-Tool** | Encrypts individual files and folders via hybrid asymmetric/symmetric transport | Python, Tkinter, RSA-2048 OAEP, AES-CTR, PEM export, Telegram Bot API | [`Secure-Encryption-Tool`](https://github.com/ahmedfsmaili2009-cmd/Secure-Encryption-Tool) |
| **OmniVault-AI-Enterprise** | Continuous endpoint surveillance, attack rollback, and automated telemetry triage | Python, CustomTkinter, AES-256, PBKDF2-HMAC, Dual Watchdog, Groq AI Copilot | [`OmniVault-AI-Enterprise`](https://github.com/ahmedfsmaili2009-cmd/OmniVault-AI-Enterprise) |
| **StoreSalesDeck** | Interactive pricing matrix, SPIN discovery, FAB builder, and 90-day retention planner | HTML5, Tailwind CSS, Chart.js, Vanilla JavaScript (`index.html`) | [`Store-Sales-Retention-System`](https://github.com/ahmedfsmaili2009-cmd/Store-Sales-Retention-System) |

**Academic Dossier & Live Portfolio:** [`ahmedfsmaili2009-cmd.github.io`](https://github.com/ahmedfsmaili2009-cmd/ahmedfsmaili2009-cmd.github.io) -> [https://ahmed-smail.me](https://ahmed-smail.me)

---

## Applied Machine Learning & Cybersecurity

To put coursework from the Johns Hopkins University *AI for Cybersecurity* specialization into practice, I built [`AegisMCP`](https://github.com/ahmedfsmaili2009-cmd/AegisMCP) as an independent, offline-first Windows desktop application rather than a notebook exercise. It focuses on a realistic triage constraint: when an analyst can inspect only a small number of flows, ranking quality, evidence transparency, and strict data boundaries matter as much as aggregate scores.

- **Three Locally Evaluated Models:** Logistic regression, random forest, and a multilayer perceptron trained and compared on the local CPU across identical splits and review budgets (`K = 5, 10, 20, 50`).
- **Fixed-Budget Human Review & Blind Evaluation:** Analysts record `Review` or `Dismiss` decisions for every queued flow before ground-truth labels are revealed; repeated attempts on revealed data are marked as practice.
- **Feature Masking & Resilience Analysis:** Byte-count fields (`orig_bytes`, `resp_bytes`) can be masked at inference and replaced with training medians to examine how ranking behavior shifts under missing telemetry.
- **Zeek Behavioral Analysis & Evidence Quality:** Evaluates timing recurrence, peer activity, duplicate/out-of-order records, and log rotation separately from the supervised model rankings.
- **Read-Only Local MCP Investigation:** Exposes five built-in, read-only local investigation tools (`compare_models`, `missing_fields`, `review_plan`, `evidence_row`, `explain_model`) for structured audit provenance.
- **Default-Deny Application Network Policy:** Private analysis stays offline; optional model providers and external MCP connections start disabled and are isolated from private workspaces.

On the public IoT-23 reference study (`Capture 44`, `Random Forest`, `K=20`, `26` labelled malicious flows), the model with original features placed **18 of 26 malicious flows** in the top 20 (**90% precision**, **69.2% recall**, **ROC-AUC 0.9956** — 6 capacity misses bounded by `K=20` and 2 ranking misses). Under byte-count masking at inference, the same model placed **19 of 26** in the top 20 (**95% precision**, **73.1% recall**). This is a single historical benchmark result, not guaranteed detection, perfect security, production deployment, or institutional endorsement.

---

**Credentials:** [Johns Hopkins University — AI for Cybersecurity Specialization](https://coursera.org/verify/specialization/STO0C0OA4OMP) · Google Cybersecurity · IBM Python & Ethical Hacking · Vanderbilt · Alfaisal Univ (98%)  
**Languages:** Arabic (Native) · English (Academic Fluent) · French (Academic Intermediate)
