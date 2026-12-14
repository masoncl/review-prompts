# MM: Contiguous Memory Allocator (CMA)

## Long-term pins depend on who owns the CMA range

A HugeTLB folio explicitly allocated from the dedicated HugeTLB CMA pool
owns its range in the CMA bitmap. It can be pinned in place with
`FOLL_LONGTERM`, even in `ZONE_MOVABLE`. An ordinary movable folio borrowing
space in a `MIGRATE_CMA` pageblock does not own that range: it must remain
migratable and cannot be pinned there long term. Merely residing in the
HugeTLB CMA pool is not the same as being allocated by its owner.

Trace the allocation path: `hugetlb_cma_alloc_frozen_folio()` is the explicit
allocation; `folio_test_hugetlb()` together with `folio_test_hugetlb_cma()`
(`HPG_cma`) identifies that origin. If a patch skips this allocator under
`PF_MEMALLOC_PIN` because “CMA folios cannot be pinned,” report the false
premise. An older `folio_is_longterm_pinnable()` that rejects all CMA folios
is evidence of a missing exception, not a reason to bypass the pool.
