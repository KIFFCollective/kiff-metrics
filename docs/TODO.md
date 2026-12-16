# TODO

- [ ] **[Agent]** Metrics S1 (`docs/SPEC.md`, `docs/roadmap/metrics.md`) is built. Open:
      the "Done when" needs an app with no outbound call and a write to real Analytics Engine
      (S2).
- [ ] **[Agent]** Metrics: VERIFY before S3 whether Cloudflare Web Analytics supports
      custom events and how long it keeps data (research report, marked unverified).
- [ ] **[Operator]** Later, before a browser tracker or per-account sharing goes live: with
      an adviser, confirm whether identifier-free server counts need consent; whether
      cookieless trackers that hash IP and user agent daily need a banner or count as personal
      data in the UK and EU, and whether `Sec-GPC` and `DNT` are enough; what privacy notices
      KIFF-run services need; Cloudflare's data processing terms; and browser store rules if an
      extension ever collected data. None of these is settled (D45).
- [ ] **[Operator]** Later (S5, optional): decide whether to trial Traks, and provide a
      separate Cloudflare account for it (D42, D43).
