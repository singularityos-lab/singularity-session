# Singularity Session

> [!IMPORTANT]
> Report bugs and request features in the
> [Singularity Desktop tracker](https://github.com/singularityos-lab/singularity-desktop/issues/new/choose).

The session program and compositor configuration for the Singularity Desktop.

`singularity-session` is one program with three names, installed as links:

- `singularity-labwc-session` is the entry point a display manager runs. It
  starts `sinty-compositor`, based on labwc (wrapped by `gdm-wayland-session` under GDM, or by
  `dbus-run-session` when there is no session bus) with the desktop session
  as its startup command. A compositor that fails within 30 seconds is
  started again with software rendering, then in Safe Mode.
- `singularity-desktop-session` is started by the compositor. It prepares the
  environment, starts the polkit agent, `ush-broker`, the portal and
  `singularity-session.target`, and keeps the shell running.
- `singularity-shortcut ACTION` passes a compositor key binding to the shell.

`singularity-session attach SOCKET` runs the desktop as a client of a
compositor that is already running, for systems where the compositor is a
system service.

`singularity-session greeter` runs the login screen for greetd. Build with
`-Dlogin-screen=true` to install `singularity-greeter.service`, which starts
greetd with that command and can take the place of the display manager.

### Keeping the shell running

| The shell | The session |
| --- | --- |
| exits with 79 | restarts it at once (live update) |
| exits with 0 | restarts it after a second |
| crashes twice within 3 seconds of starting | restarts it with software rendering |
| crashes 3 times within 5 minutes | restarts it in Safe Mode and records a marker |
| fails within 3 seconds 5 times in a row | ends the session |
| does not answer on the session bus 3 times, 30 seconds apart | aborts it for a core dump |

The Safe Mode marker, `$XDG_STATE_HOME/singularity/safe-mode`, names the
build that wrote it. The next session starts in Safe Mode only while the
same binaries are installed; `SINGULARITY_FORCE_NORMAL=1` skips it.

Each shell run writes its output to
`$XDG_STATE_HOME/singularity/runs/desktop-<time>-<pid>-<run>.log`, and the
eight newest are kept. Session events go to `desktop.log` and `labwc.log`
in the same directory.

### Paths

The program derives its prefix (and `lib`/`share`) from its own location,
so it works from `/opt/local`, `/usr/local`, `/usr` or a home prefix without
modification. The libexec directory comes from
`<prefix>/share/singularity/session.conf`, which Meson writes from
`-Dlibexecdir=`.

`SINGULARITY_LABWC_BINARY`, `SINGULARITY_DESKTOP_SESSION_BINARY` and
`SINGULARITY_DESKTOP_BINARY` override the programs it starts.

The desktop session records the processes it starts in
`$XDG_RUNTIME_DIR/singularity-session-helpers/<session pid>`. A new session
stops only the ones recorded by the session it replaces, after checking each
pid still runs the recorded executable, and a session stops its own when it
ends. Nothing is stopped by process name, so other sessions of the same user
are left alone.

## Build & Install

Building needs the [Foundation](https://github.com/mirkobrombin/foundation-lang)
toolchain on `PATH`.

```sh
meson setup build
meson install -C build
meson test -C build
```

Packaging that builds the program itself passes `-Dbinary=false` and
installs it as `<bindir>/singularity-session`.

## Register the session

```sh
sudo bash scripts/install-session.sh
sudo bash scripts/install-gdm-config.sh
```

## License

GPL-3.0-only - see [LICENSE](LICENSE).

## Use of Generative AI

Maintainers may use generative AI tools as assistants while working on singularity-session. Non-trivial assisted commits disclose the tool, model, and scope of the work.

AI tools may assist with code comments, documentation, repetitive code, and issue triage. Maintainers make project decisions and review every assisted change before it is merged.

Use these trailers for non-trivial assisted commits:

```plain
Assisted-by: <tool>:<model-version>
AI-Scope: <what the tool generated and the prompt or a short prompt summary>
```

Single-line completions, renames, and formatting changes do not need trailers.

Coding agents must also follow [AGENTS.md](AGENTS.md) before changing files,
creating commits, or opening pull requests.
