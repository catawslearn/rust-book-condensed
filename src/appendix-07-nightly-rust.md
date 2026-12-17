## Appendix G - How Rust is Made and “Nightly Rust”

How Rust is developed, and how that affects you.

### Stability Without Stagnation

Rust cares a _lot_ about the stability of your code: it should be a rock-solid
foundation, which is impossible if things keep changing. But without
experimenting with new features, important flaws might only be found after
release, when things can no longer change. The answer is **“stability without
stagnation”**, guided by this principle: **you should never have to fear
upgrading to a new version of stable Rust.** Each upgrade should be painless and
also bring new features, fewer bugs, and faster compile times.

### Choo, Choo! Release Channels and Riding the Trains

Rust development runs on a **train schedule**. All development happens on the
main branch of the Rust repository, and releases follow a software release
train model, also used by Cisco IOS and other projects. There are three
**release channels**:

- Nightly
- Beta
- Stable

Most developers use stable. Those who want to try experimental features use
nightly or beta.

An example, using Rust 1.5 (released December 2015) for realistic version
numbers. A new feature lands as a commit on the main branch. **Every night** a
new nightly is produced automatically by the release infrastructure, so every
day is a release day:

```text
nightly: * - - * - - *
```

**Every six weeks**, the `beta` branch is cut from the main branch that nightly
uses, and there are two releases:

```text
nightly: * - - * - - *
                     |
beta:                *
```

Most users don’t use beta directly but test against it in CI to help Rust find
possible regressions. Meanwhile, nightly continues every night:

```text
nightly: * - - * - - * - - * - - *
                     |
beta:                *
```

If a regression is found, it was caught before reaching stable. The fix is
applied to the main branch, fixing nightly, then **backported** to `beta`, and a
new beta is produced:

```text
nightly: * - - * - - * - - * - - * - - *
                     |
beta:                * - - - - - - - - *
```

Six weeks after the first beta, `stable` is produced from `beta`:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |
beta:                * - - - - - - - - *
                                       |
stable:                                *
```

Rust 1.5 is done. Since six weeks have passed, a beta of the _next_ version,
1.6, is also needed, so after `stable` branches off `beta`, the next `beta`
branches off `nightly` again:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |                         |
beta:                * - - - - - - - - *       *
                                       |
stable:                                *
```

It is called the **train model** because every six weeks a release “leaves the
station”, but it still has to travel through the beta channel before arriving
as a stable release.

- Releases come every six weeks like clockwork, so knowing one release date
  gives you the next: six weeks later.
- The next train is always coming soon. A feature that misses one release
  doesn’t have to wait long, which reduces pressure to sneak in possibly
  unpolished features near a deadline.
- You can always try the next build and check that upgrading is easy. If a beta
  doesn’t work as expected, report it so it gets fixed before the next stable
  release. Beta breakage is relatively rare, but `rustc` is software and bugs do
  exist.

### Maintenance time

The Rust project supports **only the most recent stable version**. When a new
stable version is released, the previous one reaches end of life (EOL), so each
version is supported for six weeks. (There is no LTS.)

### Unstable Features

New features in active development land on the main branch, and so in nightly,
behind a **feature flag**. To try a work-in-progress feature, you must use a
**nightly** release **and** opt in by annotating your source with the flag
(`#![feature(...)]`).

**Beta and stable can’t use any feature flags.** That is what allows new
features to get practical use before they are declared stable forever. Those
who want the bleeding edge can opt in, and those who want a rock-solid
experience can stay on stable knowing their code won’t break. Stability without
stagnation.

This book covers only stable features, since in-progress features are still
changing and will surely differ by the time they are enabled in stable builds.
Documentation for nightly-only features is online.

### Rustup and the Role of Rust Nightly

Rustup switches between release channels, globally or per project. Stable is
installed by default. To install nightly:

```console
$ rustup toolchain install nightly
```

List the installed **toolchains** (releases of Rust plus associated components).
On one of the authors’ Windows computers:

```powershell
> rustup toolchain list
stable-x86_64-pc-windows-msvc (default)
beta-x86_64-pc-windows-msvc
nightly-x86_64-pc-windows-msvc
```

Stable is the default, and most users use it most of the time. To use nightly
for one project that needs a cutting-edge feature, set an override in that
project’s directory:

```console
$ cd ~/projects/needs-nightly
$ rustup override set nightly
```

From then on, `rustc` and `cargo` inside _~/projects/needs-nightly_ use nightly
instead of your default stable, which is handy with many Rust projects. (A
checked-in `rust-toolchain.toml` file does the same per repository.)

### The RFC Process and Teams

New features go through the **Request For Comments (RFC) process**. If you want
an improvement in Rust, write a proposal, an RFC.

- Anyone can write an RFC. Proposals are reviewed and discussed by the Rust team,
  which consists of many topic subteams (full list [on Rust’s
  website](https://www.rust-lang.org/governance)) covering each area of the
  project: language design, compiler implementation, infrastructure,
  documentation, and more. The appropriate team reads the proposal and comments,
  adds its own, and eventually reaches consensus to accept or reject the
  feature.
- If accepted, an issue is opened on the Rust repository and someone implements
  it, very possibly not the person who proposed it. When ready, it lands on the
  main branch behind a feature gate (see [“Unstable
  Features”](#unstable-features)<!-- ignore -->).
- After nightly users have had time to try it, team members discuss the feature
  and how it has worked out on nightly, and decide whether it should go into
  stable Rust. If so, the feature gate is removed and the feature is stable. It
  rides the trains into a new stable release.
