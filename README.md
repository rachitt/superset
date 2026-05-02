## Automated remediation (Cognition take-home)

This fork is the target of an event-driven CVE remediation pipeline built
with the Devin API. The orchestrator watches this repository for security
issues and uses Devin sessions to open pull requests that fix them.

Orchestrator: https://github.com/rachitt/devin-vulnerability-remediator

### Problems remediated

Two scanners run against this fork. Each one files a GitHub issue with the
`auto-cve` label, which fires a webhook to the orchestrator. The orchestrator
starts a Devin session, and Devin opens the pull request.

| Source     | Issue | Vulnerability                                    | Why it matters                                                                 | PR  |
|------------|-------|--------------------------------------------------|--------------------------------------------------------------------------------|-----|
| pip-audit  | #1    | CVE-2026-27205 — Flask 2.3.3 → 3.1.3             | Flask before 3.1.3 omits `Vary: Cookie` on some session-access patterns, letting caching proxies serve a logged-in user's response to another user. Fixed by bumping the pin. | #3  |
| Bandit     | #4    | BANDIT-B324 — weak MD5 hash in `superset/key_value/utils.py:73` | `hashlib.md5()` flagged because MD5 is broken for security use (collisions are trivial). Fixed by passing `usedforsecurity=False` to declare the call non-security. | #5  |

Both pull requests were authored end to end by Devin — clone, edit, verify,
PR with no manual code changes from me. The orchestrator only filed the
issues and dispatched the sessions.
