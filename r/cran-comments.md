## Submission

This is an update of s3pe, from 0.3.0 to 0.3.1.

* `Description` now follows the quoting rule pointed out when 0.3.0 was
  accepted: single quotes only around package, software and API names
  ('AWS S3', 'MinIO', 'Garage', 'Ceph'), none around file formats (CSV,
  JSON, Parquet, RDS, GeoJSON).
* Multipart uploads send their parts in parallel (four at a time by
  default, `s3_config(parallel = )`), through
  `httr2::req_perform_parallel()`; the package now imports 'httr2' 1.1.0 or
  later.
* One author was added (Hortênsia Nunes Braz de Oliveira). The maintainer
  and his address are unchanged.

## R CMD check results

0 errors | 0 warnings | 1 note locally (macOS, R 4.6.0, `--as-cran`). The
note is local to this machine: "Skipping checking HTML validation: 'tidy'
doesn't look like recent enough HTML Tidy."

## Reverse dependencies

There are no reverse dependencies.

## Notes for reviewers

* Every request needs an endpoint and credentials, so no example or
  vignette chunk can run on CRAN: examples are guarded with
  `@examplesIf interactive()` and the vignette is not evaluated.
* The test suite runs fully offline against a fake server through
  `httr2::local_mocked_responses()`, the parallel requests included; the
  one live test is skipped unless the environment variables
  `S3PE_TEST_BUCKET` and `S3PE_ENDPOINT` are set.
* Network failures raise classed errors (not warnings) by design: the
  package moves data a pipeline depends on, and a silent empty result
  would be worse than a stop. Nothing in the package reaches the
  internet during `R CMD check`.
