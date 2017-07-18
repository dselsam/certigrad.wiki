We made many mistakes over the course of developing Certigrad, and we try to document them here so future developers need not repeat them. Some of these design errors were not catastrophic and are still present in the Certigrad codebase, so we strongly encourage you to read this document in addition to the Certigrad codebase before attempting a similar project on your own.

### Catastrophic mistakes

We only made one catastrophic mistake during development that required a major refactor: we omitted the shape information from the type of tensors. Specifically, in our first attempt at building Certigrad, we used the non-dependent type `T : Type` for tensors. The problem with `T : Type` is that a `T` has no algebraic structure. For example, there is no `0 : T`, no `1 : T`, and no meaningful notion of `+`. The solution is to store the shape of the tensor in the type (`T : list nat -> Type`), since for any particular shape, the type of tensors with that shape has nice algebraic properties. If you are developing a similar project on your own, we strongly recommend using the latter representation for tensors.

### Non-catastrophic mistakes




