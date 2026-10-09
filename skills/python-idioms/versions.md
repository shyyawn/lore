# Python 3.10 → now — what to write

Gate every row on `requires-python` / `.python-version`. Do not use a
symbol newer than that pin. Write the **After** form. Ruff UP is the
backstop ([modernizers.md](modernizers.md)).

## 3.10 — match, `X | Y`, builtin generics, strict zip

| Before | After |
| --- | --- |
| `Optional[int]`, `Union[A, B]` | `int \| None`, `A \| B` |
| `List[str]`, `Dict[str, int]`, `Tuple[int, ...]` | `list[str]`, `dict[str, int]`, `tuple[int, ...]` |
| `if kind == "a": … elif kind == "b":` on a closed set | `match kind:` with `case` |
| `zip(a, b)` that must be equal length | `zip(a, b, strict=True)` |
| `from __future__ import annotations` only for `list[str]` | builtin generics work at runtime on 3.9+; keep the future import for forward refs until 3.14 |

`match` is structural. Keep `if` for boolean predicates.

## 3.11 — TaskGroup, ExceptionGroup, tomllib, Self

| Before | After |
| --- | --- |
| `asyncio.gather` of work that must all finish or cancel | `async with asyncio.TaskGroup() as tg: tg.create_task(…)` |
| `except Exception` around several concurrent failures | `except*` / `ExceptionGroup` |
| `import tomli as tomllib` on 3.11+ | `import tomllib` |
| `TypeVar("T", bound="C")` for a method returning the class | `Self` |
| `asyncio.wait_for(coro, t)` | `async with asyncio.timeout(t):` |

`tomllib` is **read**. Writing TOML still needs a writer (`tomli-w`) if
you must emit it. Do not add `toml`.

## 3.12 — type params, `type` statement, override

| Before | After |
| --- | --- |
| `T = TypeVar("T")` / `class C(Generic[T])` | `class C[T]:` / `def f[T](x: T) -> T:` |
| `Point: TypeAlias = tuple[int, int]` | `type Point = tuple[int, int]` |
| override with no marker | `@override` (`typing.override`) |
| `**kwargs: Any` | `TypedDict` for `**kwargs` (PEP 692) when the keys are known |

F-string quoting rules are relaxed. Nested quotes in an f-string are
fine. Do not go back to `'%s' % x`.

## 3.13 — TypeIs, TypeVar defaults, ReadOnly, dead batteries gone

| Before | After |
| --- | --- |
| `TypeGuard[T]` when a true result *is* `T` | `TypeIs[T]` |
| `TypeVar("T")` with a repeated default | `class C[T = int]:` |
| `TypedDict` field that must not be written | `ReadOnly[int]` |
| `import cgi` / `asyncore` / `telnetlib` | those modules are removed. Do not restore them |

Free-threaded 3.13 is experimental. Do not enable it as a drive-by.

## 3.14 — deferred annotations, t-strings, uuid7

| Before | After |
| --- | --- |
| `from __future__ import annotations` as cargo cult | omit it — deferred is the default |
| quoting forward refs `'User'` | `user: User` |
| reading `obj.__annotations__` | `annotationlib.get_annotations` |
| `uuid.uuid4()` when the key should sort by time | `uuid.uuid7()` (`identity` owns v7 vs v4) |
| `f"SELECT {id}"` passed to a sanitizer you own | `t"SELECT {id}"` → `Template`, then process. `f""` still formats |
| `heapq._heapify_max` / a negation wrapper | `heapq.heapify_max` |

Do not bump to 3.14 to unlock `uuid.uuid7`. Do not default the process
to free-threaded (supported, still optional).

## 3.15 — lazy imports, frozendict, sentinel, unpacking

| Before | After |
| --- | --- |
| import at top that is only used on one path | `lazy import json` / `lazy from pathlib import Path` (module scope) |
| import inside the function to dodge startup | `lazy import` at the top. Not `lazy` inside the function |
| `types.MappingProxyType(d)` / a frozen-dict package when you need hashable | `frozendict(d)` / `frozendict(x=1, y=2)` |
| `MISSING = object()` when `None` is valid data | `MISSING = sentinel("MISSING")`; compare with `is` |
| `[x for xs in groups for x in xs]` as a flatten | `[*xs for xs in groups]` (also `{*s for s in sets}`, `{**d for d in dicts}`) |
| `open(path)` with no encoding, hoping for UTF-8 | still pass `encoding="utf-8"` when the pin includes 3.14 and below |

`lazy` is a soft keyword at **module** scope only. Not in a function,
class, or `try`. Not `import *`. Not `from __future__`. Failure raises
at first use, not at the import line.

`frozendict` is not a `dict` subclass. `isinstance(x, dict)` is false.
Use `collections.abc.Mapping` when both must pass.

`sentinel(name)` returns a **new** object each call. Assign once at
module scope. `None` stays the default when `None` is not valid data.

UTF-8 is the `open` default (PEP 686). Pass `encoding=` anyway when
the same file must run below 3.15.

Do not bump to 3.15 to unlock `lazy import`. Do not set
`-X lazy_imports=all` or `PYTHON_LAZY_IMPORTS=all` as a drive-by.
Free-threaded remains optional. Experimental JIT remains experimental.
