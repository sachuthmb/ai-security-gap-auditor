# 🛡️ AI-Generated Software Security Gap Auditor (Language-Agnostic No-Code Workflow)

A structured, **language-agnostic no-code AI workflow** built with Claude Projects to audit AI-generated ("vibe-coded") software project packages—regardless of programming language or framework—by inspecting file trees, configs, dependencies, and key code entrypoints.

---

## 🎯 Why This Project?
AI tools often generate working starter apps while skipping critical security defaults across the stack. Instead of checking one isolated snippet, this workflow performs a **project-wide first-pass security audit** to catch cross-file and package-level gaps before deployment.

---

## ⚙️ How It Works
Built using structured **prompt engineering & guardrails** inside a free Claude Project (`claude.ai`):
1. **Input:** Paste a project package summary (file tree, stack, dependency manifest, config excerpts, and key route/entrypoint files—in any language).
2. **Universal Audit Rules (`prompts/security_gap_auditor.md`):** Evaluates the package across 6 universal security domains:
   - Identity, AuthN & AuthZ
   - Input Trust & Injection
   - Secrets, Config & Exposure
   - Supply Chain & Build Integrity
   - Data & Fail-Open Logic
   - Logging, Monitoring & Auditability
3. **Output:** Produces a **Detected Stack & Coverage Map**, **Executive Risk Summary**, **Cross-File Gap Table (Critical → Low)**, **Top 3 Pre-Ship Actions**, and a **Manual Verification Disclaimer** separating confirmed findings from unverified runtime risks.

---

## 📂 Repository Structure
```text
├── README.md
├── prompts/
│   └── security_gap_auditor.md          # Language-agnostic, package-level system prompt
├── examples/
│   └── sample_project_package/
│       ├── tree_and_stack.txt           # File tree + language/framework summary
│       ├── package_manifest.json        # Sample dependency manifest excerpt
│       ├── app_entry_and_route.txt      # Representative route/server excerpt
│       └── audit_report.md              # Multi-file security gap report
└── screenshots/
    └── package_audit_demo.png           # Screenshot of the workflow output
```

---

## ⚠️ Disclaimer & AI Diligence Note
This is a **No-Code AI Workflow / Static Review Prototype** built alongside the **Claude 101** certification. It helps catch obvious code, config, and dependency omissions across any stack, but it is **not** a substitute for live penetration testing, SAST/DAST scanners, or infrastructure security reviews. Always verify findings manually before production deployment.
