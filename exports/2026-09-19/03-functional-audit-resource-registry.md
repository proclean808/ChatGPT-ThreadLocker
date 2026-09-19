# Functional audit + resource registry direction

Audit findings from canonical repo:
- dashboard feature tiles are largely visual-only
- dashboard newsletter simulates success
- footer newsletter writes to Supabase
- tracking uses local component state and stale seed dates
- Request Application Review does nothing
- Schedule Mock Pitch Session does nothing
- several template controls lack execution
- pricing includes coming-soon/mailto behavior and unsupported feature claims
- footer contains placeholder links
- tests include trivial assertions rather than end-to-end behavior
- hard-coded vanity statistics require evidence or removal

Target pipeline:

DISCOVER → NORMALIZE → DEDUPLICATE → PRIMARY-SOURCE VERIFY → FRESHNESS → QUALIFY → RESOURCE REGISTRY → FOUNDER MATCHING
