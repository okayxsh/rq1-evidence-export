RQ1 full archive, 2026-12-16
=============================

WHAT THIS IS
A gzip-compressed tar archive, split into 3 parts of at most 90,000,000 bytes each.
Parts: rq1-full-20261216.tar.gz.part-000 ... part-002
Total archive bytes: 257829575
Largest part bytes: 90000000

HOW TO REASSEMBLE AND EXTRACT
    cat rq1-full-20261216.tar.gz.part-* | tar -xzf -
Run from the directory that contains the parts. Files are extracted with their paths relative to /home/researcher.

SCOPE
Paths come from inventory/inventory-sha256.txt (generated 2026-12-16; 75,317 regular files).
The archive contains 75307 files: the inventory list minus everything under rq1-export-20261216/ and minus any .venv or model-blob path (none were in the list).
Included trees: rq1-evidence/, every rq1-* and .rq1-* folder under /home/researcher (except rq1-export-20261216), Hermes-Research-, and Hermes-Research-phase1-f71b4da.
The file list is in file-list.txt (this folder).

EXCLUSIONS AND WHY
- .venv directories: excluded from the inventory and the archive.
- Ollama model weights: the execution folders contain symlinks into /usr/share/ollama/.ollama/models/blobs/. Symlinks were not followed, so no blob content is in the archive.
- rq1-export-20261216/ (including its inventory/ folder): excluded from this archive. It holds the export outputs, not RQ1 source material.

ENGINEERING TREES
Both are included: rq1-engineering-500-runs (24848 files in this list) and rq1-evidence/engineering-500-20261104 (17297 files in this list). Their contents were NOT compared against each other. Sampling showed the file names overlap but the directory layouts differ.

VERIFICATION
Archive was reassembled into a temporary folder and every file in file-list.txt was checked against inventory-sha256.txt for size and sha256. Result: all 75307 files matched, 0 missing, 0 extra. Extracted regular files: 75307. The temporary folder was then deleted.

CHECKSUMS
SHA256SUMS-parts.txt holds sha256 of each part.
