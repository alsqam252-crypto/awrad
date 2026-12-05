# Awrad (متابع أورادي)
- `index.html` is the whole app and the source of truth. Data lives in localStorage `habits-v1`; keep old data loading (`clean()`).
- Every release: bump `VERSION` in index.html, `version.json`, and the cache name in `sw.js` together, so open copies update themselves.
- UI text is Egyptian Arabic; say ورد / أوراد.
