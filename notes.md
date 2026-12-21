# notes: where every number on the page comes from

The page makes one promise: a figure appears there only if it can be traced to a run. This file is that trace. If a number is not listed here, it should not be on the page.

## The page itself

These are measured in the visitor's browser at load, not written down here, because a number about a page should come from the page.

| Shown | Source |
| --- | --- |
| This document | `PerformanceNavigationTiming.transferSize`, falling back to `encodedBodySize`, then `decodedBodySize`. The bar is that value against a 100 KB budget. |
| Requests | `performance.getEntriesByType('resource').length + 1`, so the document counts as one. |
| Script | The byte length of every inline `<script>` in the document, measured with `Blob([text]).size`. There are no external scripts, so this is the entire JavaScript payload. |
| Layout shift | Cumulative `layout-shift` entries via `PerformanceObserver`, excluding shifts within 500 ms of input (`hadRecentInput`), the standard CLS definition. A browser without `layout-shift` support gets `n/a`, not a zero it cannot measure. |

With scripting off, the panel hides itself and one line takes its place saying it cannot measure anything. A panel of dashes under a caption claiming a measurement would be the page lying in its own first screen.

A local Lighthouse run scores 100 for performance, accessibility, best practices and SEO, with CLS 0 and no render-blocking resources. The number that matters is the one your browser reports in the panel, not that run.

## The work section

There are no figures in it, and that is the point rather than an omission. The systems described are the employer's, so what appears is the shape of the work, not its metrics: no volume, no latency, no headcount, no revenue. The patterns named (keyset paging with a progress marker written after the write, an export that has to agree with the screen that requested it) are the parts that generalise to any system of that size, and they are described as technique, not as a result.

**What was subtracted.** Everything specific to the employer's product, their vendors, their internal tools and their incidents. If a claim about that work could only be checked by someone inside the company, it is not on the page.

## Memora

| Shown | Source |
| --- | --- |
| 0.850 recall@1 | Retrieval scored on a 20-query set built from real captures, recall@1 per query. |
| 0.975 recall@5 | Same run, recall@5 per query. |
| 20 | The size of that eval set. |
| 35 | Tests passing at the last full run. |

**What was subtracted.** Twenty queries is a small eval and is reported as twenty queries, not as retrieval quality. Keyword retrieval beat the vector retriever on this set, so keyword is the default; that is a result, not a preference. Tesseract is the weak link in the pipeline. The structuring step ran through an agent by hand, so the hosted-model path is not wired and nothing leaves the machine.

**Method.** Keyword and vector retrieval were scored on the same query set against the same index, so the comparison varies one thing. Tests cover capture, storage, retrieval and the answer path.

## Wapsi

| Shown | Source |
| --- | --- |
| 103 tests | The full suite, plus 9 cases that run against a real Postgres instance rather than a mock. |
| 0/6 | Blind eval, first run. The parser rejected the files, so the detectors never saw them. |
| 5/6 | Same eval once the reader was correct. |
| 0 | False alarms on that run. |

**What was subtracted.** The 0/6 stays in the record because it is the true number for a detector whose reader was broken, and removing it would make the eval look cleaner than the work was. One bank statement format is supported, so the parser claim stays narrow. Complaint sending, key rotation and TLS are deliberately unbuilt.

**Method.** The blind eval was written from the RBI rules alone, before the detectors existed, then run against statements the code had not seen. Misses and false alarms were counted separately.

## Ledgerlens

| Shown | Source |
| --- | --- |
| v0 | The deterministic core is committed. |
| 0 | Model calls in the current path, because the model is not wired. |
| none | No eval exists. There is no number to quote, and the page says so. |

**What was subtracted.** Everything that would make this look finished. It is a skeleton, and the page states that instead of implying a result.

## Updating a number

Change the page, change this file, same commit. If a figure cannot be reproduced, it comes off both.
