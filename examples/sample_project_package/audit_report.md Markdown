# Sample Security Gap Audit Report

## 1. Detected Stack & Coverage Map
* **Detected Stack:** Node.js / Express + MongoDB + React.
* **Inspected:** File tree, `package.json` excerpt, `server.js` excerpt.
* **Not Provided:** `.env` contents, `frontend/src/App.jsx`, lockfile (`package-lock.json`).

## 2. Executive Risk Summary
**Not safe to deploy.** The biggest cross-file risk is that anyone on the internet can delete any user's task with zero authentication, combined with an exposed `.env` file and unpinned dependencies.

## 3. Cross-File & Package Security Gaps

| Scope (File/Layer) | Category | What Is Missing | Severity | Exact Fix Needed |
| :--- | :--- | :--- | :--- | :--- |
| `backend/.env` | Secrets & Exposure | `.env` file appears in repo tree | **Critical** | Add `.env` to `.gitignore`, remove from Git history, and rotate all secrets. |
| `backend/server.js` | AuthN & AuthZ | No login or ownership check on `DELETE /api/tasks/:id` | **Critical** | Add auth middleware and verify `task.ownerId === req.user.id` before deleting. |
| `backend/package.json` | Supply Chain | `"express": "*"` unpinned version & missing lockfile | **High** | Pin exact versions and commit `package-lock.json` to prevent breaking/malicious updates. |
| `backend/server.js` | Config / Exposure | Open `cors()` allows requests from any domain | **Medium** | Restrict CORS to your exact frontend domain via environment config. |
| `backend/server.js` | Logging & Audit | No audit log for delete actions | **Medium** | Log who deleted which task ID and when (without logging secrets/tokens). |

## 4. Top 3 Pre-Ship Actions
1. Remove `.env` from version control and rotate exposed keys.
2. Protect the `DELETE` route with authentication and ownership checks.
3. Pin dependency versions in `package.json` and commit a lockfile.

## 5. Manual Verification Disclaimer
* Cannot verify MongoDB network/firewall rules or whether HTTPS is enforced in production.
* Cannot inspect actual secret values inside `.env` or frontend code (`App.jsx`) since they were not provided.
