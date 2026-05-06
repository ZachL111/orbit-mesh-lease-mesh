# Orbit Mesh Lease Mesh Walkthrough

I use this file as a small checklist before changing the SQL implementation.

| Case | Focus | Score | Lane |
| --- | --- | ---: | --- |
| baseline | quorum health | 223 | ship |
| stress | lease drift | 198 | ship |
| edge | replica lag | 211 | ship |
| recovery | membership churn | 164 | ship |
| stale | quorum health | 230 | ship |

Start with `stale` and `recovery`. They create the widest contrast in this repository's fixture set, which makes them better review anchors than the middle cases.

The useful comparison is `quorum health` against `membership churn`, not the raw score alone.
