CLEAN CORE EXPORT: rq1-core-clean-20261216.zip

Built from rq1-core-20261216.zip (unzipped to a scratch copy). The original zip and all other files are unchanged.

Entries in the clean zip: 12,930 files. Size: 55330056 bytes.
SHA-256 of the clean zip: 9e5b7a17d7abc4ee9bd0d78313e5c8f33390036066403aaf6125c6972143aa2e

EXCLUDED (25 files, exactly as listed in the scratch copy)
1. extras/ollama-journal-since-2026-12-14.txt
   Reason: excluded as requested for this clean copy. The loose scan (token / sk- / password / api_key) matches many lines in it. Its individual contents were not reviewed.
2. The 24 files named ollama-server.log under rq1-evidence/ (check-20261102..., protocolfix-01-20261102..., repeat-01-20261103..., including the four-gpu-benchmark folders).
   Reason: excluded as requested for this clean copy. The loose scan matches lines in them. Their individual contents were not reviewed.

FLAGGED BY THE TIGHTER REAL-KEY SCAN: none.
The tighter scan (ghp_ + 20 chars, github_pat_ + 20 chars, sk- + 20 chars, AKIA + 16 chars, PEM private-key headers for RSA/OPENSSH/EC, "Authorization: Bearer") matched 0 files in the core zip, so no file was excluded for that reason.

NOT EXCLUDED, but noted
- Source files that contain the identifiers api_key or password (e.g. Hermes-Research-/src/rq1/hermes/models.py, adapter.py, src/rq1/setup/runner.py, src/rq1/autopilot/packaging.py, and copies in rq1-evidence). They match only as code identifiers; the tighter scan found no key values in them.
- extras/ollama-ps.txt and extras/nvidia-smi.txt are kept.

The full list of hashed files is in SHA256SUMS-clean.txt.
