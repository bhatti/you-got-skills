# findings.json Schema

The one machine-readable result every review skill writes. Scripts read it to post comments, decide gates and compute metrics, so keep the shape exact.

```json
{
  "pr_url": "<url>",
  "base_sha": "<sha>",
  "head_sha": "<sha>",
  "verdict": "APPROVE | REQUEST_CHANGES | COMMENT",
  "findings": [
    {
      "severity": "P1 | P2 | P3 | QUESTION",
      "confidence": "HIGH | MEDIUM | LOW",
      "title": "<short one-line title>",
      "file": "<path or empty string>",
      "line": <line number or null>,
      "in_pr": true,
      "domain": "correctness | security | api | sre | testing | architecture | maintainability",
      "description": "<what is wrong and why it matters, plain language>",
      "evidence": "<command and output, or the quoted lines>",
      "fix": "<the change and why it fixes the cause>",
      "comment": "<1-3 plain sentences ready to post>"
    }
  ],
  "claims": [{"claim": "<text>", "status": "proven_by_test | proven_by_reading | not_verified", "ref": "<test or file:line>"}],
  "sloppiness": {"verbosity_pct": null, "high_cc_functions": null},
  "summary": "<one sentence>"
}
```

- `verdict`: any P1 means `REQUEST_CHANGES`; only P2, P3 or QUESTION means `COMMENT`; nothing means `APPROVE`.
- `in_pr` is `false` for an adjacent issue; those never change the verdict.
- `sloppiness` is measured on the lines this PR adds (`shared/sloppiness-metrics.md`): `verbosity_pct` and `high_cc_functions` come from `python3 -m scripts.common.prior_art --base <sha> --head <sha> --json prior-art.json` (`added.ratio` x 100 and `len(high_cc)`); add what only reading finds (delegators, wrapper-of-wrappers) only when you can name the lines. Use `null` for what you could not measure, never an estimate and never `0` for "unknown"; reports show it as "not assessed".
