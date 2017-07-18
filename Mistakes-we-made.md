We made many mistakes over the course of developing Certigrad, and we try to document them here so future developers need not repeat them. Some of these design errors were not catastrophic and are still present in the Certigrad codebase, so we strongly encourage you to read this document in addition to the Certigrad codebase before attempting a similar project on your own.

# Catastrophic mistakes

We only made one catastrophic mistake during development that led us to a brick wall: we omited the shape information from the type of tensors.





