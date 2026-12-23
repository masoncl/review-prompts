# MM Contiguous Memory Allocator

## Long-Term Pinnability of CMA Folios

A `MIGRATE_CMA` pageblock can contain both folios allocated by the CMA
area's owner and movable folios borrowed through the buddy allocator.
The pageblock migratetype alone cannot distinguish the two.

Owner-allocated folios can be pinned in place long term, even in
`ZONE_MOVABLE`. Borrowed folios must remain migratable so CMA can satisfy
future contiguous allocations. `FOLL_LONGTERM` must migrate them out of
the CMA area or fail.

**REPORT as bugs**
- Rejecting a long-term pin on an owner-allocated folio or bypassing the
  owner's allocator under `PF_MEMALLOC_PIN` solely because the range is in
  a `MIGRATE_CMA` pageblock
- Allowing a long-term pin on a borrowed folio without first migrating it
  out of the CMA area
