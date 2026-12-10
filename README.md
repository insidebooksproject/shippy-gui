# shippy-gui has moved

`shippy-gui`, the Inside Books Project's app for shipping to a typed address
("Ship Manual"), is now part of
[shippy](https://github.com/insidebooksproject/shippy) (`src/shippy/gui`),
where it was merged with its history on 2026-11-28. The stations run it from
there:

```sh
uvx --from "shippy[gui] @ git+https://github.com/insidebooksproject/shippy.git@deploy" shippy-gui
```

This repository is only a pointer now. Its code up to the merge is in its
history (`5a0e40a`, the last `deploy` the stations ran) and in shippy's.
