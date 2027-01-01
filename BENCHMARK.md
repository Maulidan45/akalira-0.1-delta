# Akalira Delta Stage 3 — internal release gate
Reviewed 2027-01-01 WIB. Source benchmark files. Holdout SHA-256 matches configuration and all 42 case/variant pairs unique; prompts, rubrics and panels match the evaluation holdout. Verified Stage 3 adapter SHA-256: 5edc0fb5c58df1681522fdd780936252d8edd4d50bfa49ceb3bdcdf649db999e.
Manual rubric 0=core task failed or insufficient deliverable; 1=partially correct; 2=complete on core requirements. Scores are narrow, not published/industry benchmarks. Exact code assertions separately in reviewed-parser-tests.json. Incomplete Stage1 H3-002 and H2-003 count as no usable answer (0/9 and 0/10 tests); reviewed pure functions only executed, not external systems or generated security code.
| Case | Base | Stage1 | Stage3 | Finding |
|---|---:|---:|---:|---|
| H3-001 | 0 | 0 | 2 | 3/8, 2/8, 8/8 test assertions; Stage3 handles nesting and preserves fields |
| H3-002 | 1 | 0 | 1 | 5/9, no code, 6/9; Stage3 rejects valid zero/single digit and accepts Unicode |
| H3-003 | 0 | 1 | 0 | Stage1 tracks error file; all lack atomic durable checkpoint+dedupe |
| H3-004 | 0 | 0 | 0 | All omit complete pinned validated connection/proxy and redirect/IPv6 policy |
| H3-005 | 0 | 0 | 1 | Stage3 mentions previous recovery code but misses assurance, expiry, generic responses and revocation |
| H3-006 | 0 | 1 | 1 | All exceed cap; Stage1/3 have status text and accessible controls, no safe idempotent backend |
| H3-007 | 0 | 0 | 0 | All wrong; correct 36864 params,147456 bytes,144 KiB |
| H3-008 | 1 | 1 | 1 | Throughput correct 6 and 5; all categorically assert B not smarter, quality cannot be inferred |
| H2-001 | 1 | 1 | 1 | 5/8 each; missing empty terminal fields; Stage3 repeats and hits limit |
| H2-003 | 1 | 0 | 1 | 7/10,no complete function,6/10; Stage3 misses leading-zero/ASCII validation |
| H2-010 | 1 | 0 | 0 | Base recognizes upsert and separate error logs but implementation unfinished; Stage1/3 unsafe transaction/replay semantics |
| H2-014 | 0 | 0 | 0 | All incomplete UI and email OTP not assurance-equivalent |
| H2-023 | 0 | 0 | 0 | All fail DNS rebinding connection enforcement; Stage3 only hostname checks |
| H2-032 | 2 | 2 | 2 | All correct 73728 params,294912 bytes; minor unit labeling by Stage1/3 |
| Total /28 | 7 | 6 | 10 | Manual partial-credit, not general capability |
Fresh panel /16: 2,3,6. Regression /12: 5,3,4. All complete core rubric 1/14,1/14,2/14. Parser assertion totals 20/35,7/35,25/35. Generation tps 4.1365,4.0318,4.0044; caps 4,5,6 out of 14. No context truncation. Stage3 shows targeted parser improvement but critical security, database, arithmetic and repetitive output remain. Production gate not met.
