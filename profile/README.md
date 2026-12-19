<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="puy-logo-dark.svg">
    <img src="puy-logo.svg" alt="Puy" width="320">
  </picture>
</p>

<p align="center">
  An Object Pascal implementation modeled on the feel of writing Delphi code.
</p>

<p align="center">
  <a href="https://puy-lang.org">Website</a> ·
  <a href="https://puy-lang.org/playground/">Playground</a> ·
  <a href="https://github.com/puy-lang/puy">Source</a> ·
  <a href="https://crates.io/crates/puy">crates.io</a>
</p>

---

Puy compiles Pascal source to bytecode and runs it on a stackless VM written in Rust,
aiming at single native binaries, WASI and the browser from the same source.

- **Familiar Pascal.** Delphi's syntax, deterministic lifetime management, and the names
  of commonly used units and routines.
- **Modern features.** Dynamic arrays, slices and collections follow modern languages
  such as Python, Go and Rust.
- **Safe by default.** Mistakes are reported as compile errors or exceptions instead of
  passing silently.
- **Written by people and coding agents.** Knowledge of Delphi carries over, and
  diagnostics come with suggested fixes and machine-readable output.

Install the latest release on Linux and macOS:

```sh
curl -fsSL https://github.com/puy-lang/puy/releases/latest/download/install.sh | sh
```

On Windows (PowerShell):

```powershell
irm https://github.com/puy-lang/puy/releases/latest/download/install.ps1 | iex
```

Then run a program, or start a package with `puy init`:

```pascal
program Hello;

begin
  WriteLn('Hello, Puy!');
end.
```

```sh
$ puy run hello.pas
Hello, Puy!
```

See [Installation](https://puy-lang.org/getting-started/installation/) on the website for
the platforms and other ways to install, or try Puy in your browser with the
[Playground](https://puy-lang.org/playground/).

Puy 0.2.0 is an early release. It does not promise compatibility with Delphi or Free
Pascal.

## Repositories

| Repository | Description |
|---|---|
| [puy](https://github.com/puy-lang/puy) | The compiler, VM, runtimes and the `puy` command |
| [puy-lang.github.io](https://github.com/puy-lang/puy-lang.github.io) | The built website served at [puy-lang.org](https://puy-lang.org) |

Puy is developed in a separate repository; the public repositories receive a snapshot
for each release. Issues and pull requests are not accepted for now.
