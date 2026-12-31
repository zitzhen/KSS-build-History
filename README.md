# kzhento-Software-Source build logs

Build logs of every publish run of
[kzhento-Software-Source](https://github.com/zitzhen/kzhento-Software-Source), the apt repository
published at <https://apt.kzhento.zitzhen.cn>.

Each directory is one publish run, named `<date>-<run-id>` in UTC, and
contains one `<owner>-<repo>.log` per package built in that run. Nothing
is deleted, so older runs stay available.

The `.deb` packages built by a run are attached to that run's release,
not committed here: the git history holds text only, and a package can
still be downloaded from the release without cloning.

The same logs are also served over HTTPS under the apt repository at
<https://apt.kzhento.zitzhen.cn/log/>.

## Run index

| Run | Date (UTC) | Packages | Release |
| --- | --- | ---: | --- |
| [`2026-12-31-53023706856/`](https://github.com/zitzhen/KSS-build-History/tree/main/2026-12-31-53023706856) | 2026-12-31 | 6 | [release](https://github.com/zitzhen/KSS-build-History/releases/tag/2026-12-31-53023706856) |
| [`2026-12-16-49810165818/`](https://github.com/zitzhen/KSS-build-History/tree/main/2026-12-16-49810165818) | 2026-12-16 | 1 | [release](https://github.com/zitzhen/KSS-build-History/releases/tag/2026-12-16-49810165818) |
| [`2026-12-10-48609866348/`](https://github.com/zitzhen/KSS-build-History/tree/main/2026-12-10-48609866348) | 2026-12-10 | 3 | [release](https://github.com/zitzhen/KSS-build-History/releases/tag/2026-12-10-48609866348) |
| [`2026-12-03-47128400663/`](https://github.com/zitzhen/KSS-build-History/tree/main/2026-12-03-47128400663) | 2026-12-03 | 3 | [release](https://github.com/zitzhen/KSS-build-History/releases/tag/2026-12-03-47128400663) |
| [`2026-12-02-46915188693/`](https://github.com/zitzhen/KSS-build-History/tree/main/2026-12-02-46915188693) | 2026-12-02 | 3 | [release](https://github.com/zitzhen/KSS-build-History/releases/tag/2026-12-02-46915188693) |

Each release named after a run carries that run's log files and the
`.deb` packages it built as release assets, so a run can be downloaded
without cloning.
