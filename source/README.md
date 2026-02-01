## maker-pdf

```sh
uv run --with pip python -m pip download \
  'marker-pdf[full]' \
  -d ./source/maker-pdf \
  --platform win_amd64 \
  --python-version 3.13 \
  --abi cp313 \
  --only-binary=:all:

tar -czvf "./storage/maker-pdf.tar.gz" "./source/maker-pdf/whl"
```

