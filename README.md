# TP2

## Développement

```bash
uv sync
```

ou

```bash
python -m pip install -r requirements.txt
```

### mémo export requirements.txt

```bash
uv lock
uv export --format requirements-txt --no-hashes -o requirements.txt
```
