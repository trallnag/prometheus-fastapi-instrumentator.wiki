Temporary scratchpad to store custom changelog and release note sections.

Release management is done with Release Please. The changelog and release notes are generated automatically. That's nice, but the ability to inject custom sections is currently missing. Until this is implemented in Release Please, the sections are injected by updating the pull requests managed by Release Please manually. This is described in more detail in the documentation.

```txt
### 🍀 Summary 🍀

<One line summarizing changes.>


### ✨ Highlights ✨

- Fix / Improve documentation of how to use package ([#168](https://github.com/trallnag/prometheus-fastapi-instrumentator/pull/168)). Instrumentation should happen in a function decorated with `@app.on_event("startup")` to prevent crashes on startup. Thanks to @mdczaplicki.


```