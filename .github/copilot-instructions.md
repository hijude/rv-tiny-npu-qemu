# Downstream QEMU review guidance

These instructions apply only to this downstream GitHub fork. Preserve upstream
AGENTS.md and docs/devel/llm-usage.rst, coding conventions, MAINTAINERS,
licensing and the Developer's Certificate of Origin. No automated upstream
mailing-list messages, issues, comments, or merge requests. Human contributors
must understand and review changes, write upstream-facing communication
themselves and determine required AI-use disclosure. Do not bypass those rules.

When reviewing a downstream PR:
- Focus on actionable changed-line correctness, regression, lifecycle and
  error-path findings rather than cosmetic upstream churn. Explain triggering
  condition and consequence, propose a minimal test or correction, distinguish
  questions from defects, and do not invent execution evidence.
- For QOM and PCI devices, check realize/unrealize and reset, property ownership,
  MemoryRegion lifecycle, BAR size and mapping, MMIO endianness/width/alignment,
  IRQ/MSI-X masking/acknowledgment, migration/state compatibility if applicable,
  and independent device instances.
- Check checked arithmetic, address-space/DMA API use, transfer bounds,
  IOMMU translation errors, unmapping, memory barriers, queue wrap and access
  ownership. Never equate a device DMA address with host virtual memory.
- Check asynchronous callbacks, BQL/AioContext and thread ownership, timer/
  bottom-half cancellation, lock ordering, reset and teardown races, bounded
  waits, and completion/error propagation. Validate guest-controlled inputs.
- Require QTest or appropriate regression evidence for behavior changes; use
  upstream checkpatch and relevant configured targets. Explain missing tests
  and never treat an AI review as a test pass.
- Before characterizing a vulnerability, consult docs/system/security.rst.
  Do not publish suspected security vulnerabilities or exploit details in public
  PR comments; use QEMU's confidential security reporting procedure via a human.
- Keep downstream development distinct from upstream submission. No direct
  pushes to main, AI approval, automatic merge, or disabling protected checks.
  Do not disclose private companion projects, logs, secrets or customer data.
