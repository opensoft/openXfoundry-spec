# Verify from the assembly

With Python 3.12, pip and Node.js 22 on PATH, start at the assembly root.

```sh
python3 -m venv /tmp/foundry-check
. /tmp/foundry-check/bin/activate
python -m pip install --require-hashes -r code/requirements.lock
python -m pip install --no-index --no-deps --no-build-isolation ./code
python -m pytest -q code/tests
openxfoundry --all --compare
openxfoundry --input code/src/openxfoundry/data/cases/C05/permit.input.json --compare
```

Expect 40 families, 90 variants, 144 steps and zero differences.
Replay returns the ordered report. A comparison mismatch returns status 1.
Malformed input or a missing reader returns status 2. Treat any nonzero
result as a failed verification.
