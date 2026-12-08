Wired Brain Coffee - Operations archive
=================================================

Purpose
  Closed monthly inventory exports and supporting reference files. Nothing
  in this bucket is edited after month-end review.

Layout
  inventory/<year>/inventory-<year>-<month>.csv
      Month-end green and roasted coffee counts, one file per month.
  suppliers/
      Reference notes on green coffee suppliers.

Conventions
  - Months are two digits (2025-09, 2025-10).
  - A file ending in -corrected replaces the original for the same month.
    Use the corrected file for any reporting. Keep the original for audit.
  - Files are comma-separated, one header row, UTF-8.

Current month
  The current month is NOT stored here. In-progress counts live in the
  staging bucket until month-end review is signed off, then they are moved
  to this bucket.

Owner
  Operations Analytics (ops-analytics@wiredbrain.example)
