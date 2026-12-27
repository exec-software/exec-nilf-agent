# Window discovery on Windows · November 2026

The Windows title filter follows the X11 contract. Match a case-sensitive
substring of the visible title. An empty query keeps visible windows. A
matching title cannot make a hidden window eligible.

Eleven predicate checks covered the filter. The interactive test used three
nonactivating windows and 34 controls, including negative matches. The
harness permits skip code 77 only after measuring the absence of a visible
window station and cleaning up its resources. A failed predicate or failed
teardown remains a failure.

---

Source record · NIL Framework `22516aa` · `notebook/2026-11-02-windows-port.md`
