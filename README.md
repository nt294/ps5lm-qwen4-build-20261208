# Temporary PS5LM Qwen4 native-app build

Build-only infrastructure for the public source at
[cobanov/PS5LM](https://github.com/cobanov/PS5LM), pinned to
`95dc512fc3b469341e8f42e72203ec0df78b08b1`.

No model weights, conversations, private files, console addresses, or account credentials are committed here. The workflow needs no user secrets and only read access to repository contents.

The build follows upstream's pinned-source Debian cross-build and static validation. The only local app-source changes redirect `app.log` and `llama.log` to `/dev/null`. Oversized Qwen4 is configured separately with explicit streaming arguments; no open planner/MTP pull requests are applied. Disk conversation caches must stay disabled in the runtime configuration.

The artifact includes the native PS5 app, launcher, GPL license, source pins, exact source diff, file SHA-256s and upstream static-validation result. Upstream's optional browser UI is omitted by its validation build; the native TV dashboard and HTTP inference API are present.

A successful build establishes compile/link/ELF/FSELF checks, **not console boot, model loading, inference correctness or performance**. Hardware validation is separate. No automatic deployment to any console occurs in this workflow.

PS5LM remains GPL-3.0-or-later; its public source and component notices remain available upstream and in the app artifact. This is not an official release or an affiliation with its developers or Sony.
