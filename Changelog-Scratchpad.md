Temporary scratchpad to store custom changelog and release note sections.

Release management is done with Release Please. The changelog and release notes are generated automatically. That's nice, but the ability to inject custom sections is currently missing. Until this is implemented in Release Please, the sections are injected by updating the pull requests managed by Release Please manually. This is described in more detail in the documentation.

```txt
### 🍀 Summary 🍀

<One line summarizing changes.>


### ✨ Highlights ✨

- Removed print statement polluting logs ([#157](https://github.com/trallnag/prometheus-fastapi-instrumentator/pull/157)). Thanks to all the people raising this issue and to @nikstuckenbrock for fixing it.
- Added `py.typed` file to package to improve typing annotations ([#137](https://github.com/trallnag/prometheus-fastapi-instrumentator/pull/137)). Thanks to @mmaslowskicc for proposing and implementing this.
- Changed license from MIT to ISC, which is just like MIT but shorter.
- Migrated from Semantic Release to Release Please as release management tool.
- Overall refactoring of project structure to match my (@trallnag) template Python repo.
- Several improvements to the documentation. Thanks to @jabertuhin, @frodrigo, and @murphp15.
- Coding style improvements ([#155](https://github.com/trallnag/prometheus-fastapi-instrumentator/pull/155)). Replaced a few for loops with list comprehensions. Defaulting an argument to None instead of an empty list. Thanks to @yezz123.

```