# Sanitized public reference - installation and support

This guide applies only to the fictional examples and public-safe reference architecture. It does not apply to the production corpus. Do not access, obtain, copy, import or redistribute private records, victim-identifying material, restricted or unlawful source material, or unsupported allegations.

The existing schema validator uses Python 3.12 and `jsonschema[format]>=4.23,<5`. The root package declares Node 24.x, while the checked-in quality workflow currently uses Node 22. That version mismatch remains unresolved; do not claim a fully reproducible current build until both are reconciled. No third-party Node dependencies or lockfile are declared.

After dependency review in an authorized disposable reference-only checkout, the existing commands are:

```sh
python -m pip install --disable-pip-version-check "jsonschema[format]>=4.23,<5"
python tests/validate_repository.py
npm test
npm run build
```

The static build writes the disposable dist output and may replace its previous contents; never run it in a directory containing unique evidence or a production checkout. The exact build script passed a syntax-only check using the already-installed Node runtime; no build, corpus access or domain-test run was performed in this documentation pass. That syntax result does not resolve Node engine mismatch or production acceptance.

Use README, architecture and privacy/corrections documentation for source boundaries; report issues privately under SECURITY.md. Prevent victim or private-person identification and preserve allegations as attributed claims. Association is not culpability. Existing Vercel linkage, review and publication gates remain mandatory; no public distribution or deployment is authorized.
