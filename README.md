# Hogathos

Charles Brugh. Incoming GRCC Network Administration A.A.A.S. student, Winter 2027.
Sysadmin to DevOps to agent operations.

[The Athanor](https://the-athanor.pages.dev) · [Substack](https://substack.com/@thehogsanctuary) · [LinkedIn](https://www.linkedin.com/in/charles-brugh-280371444/) · [Ko-fi](https://ko-fi.com/thehog33) · [GitHub Sponsors](https://github.com/sponsors/Hogathos)

---

## Iris

A local proxy that watches agent traffic and checks claims by reading back.

```text
CLAIM      Agent says the file was written.
READ-BACK  Iris reads the file from disk.
VERDICT    Incorrect. Run paused for human review.
```

Illustrative example. Verdicts are Correct, Incorrect, or Unverified.
No score. No LLM judge. Logs metadata only.

```text
BUILT    App Mode. Pause, redirect, stop all. Spend caps.
         Verify: local files and SQLite.
NEXT     A second user.
TESTS    622 collected.
LICENSE  AGPL-3.0.
```

Source: [github.com/Hogathos/iris](https://github.com/Hogathos/iris)

---

## Next

GRCC Network Administration and Network+.

Agents: read [AGENTS.md](AGENTS.md) before crawling the repositories.
Forks: router, seshi, interoperable, and hoi4.py are upstream/reference copies; for router, my actual Weave contribution is PR #3192, documented at [The Athanor](https://the-athanor.pages.dev).
