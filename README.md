<div align="center">

# Aanlu

**Software Engineering Student | Systems Programming & Developer Tooling**

Mexico · [GitHub](https://github.com/Aanlu) · [Email](mailto:luisantonio6641@gmail.com) · [LinkedIn](https://www.linkedin.com/in/luis-antonio-cazares-s%C3%A1nchez-b389a9311/)

I build small, well-structured software to understand how things work under the
hood. My focus is low-level C, operating-system interfaces, and the engineering
habits that keep a project understandable as it grows.

</div>

---

## What I bring

- **Systems programming in C99:** explicit state, bounded buffers, and careful
  handling of strings and process lifecycle.
- **Architecture with boundaries:** platform-specific code stays behind
  interfaces, so the core can be reasoned about independently.
- **Verification:** automated tests with CTest, plus manual checks in a real
  terminal when behavior is user-facing.
- **Professional Git workflow:** issue-driven development, small pull requests,
  Conventional Commits, milestones, labels, and protected `main`.
- **Documentation that scales:** README, contributing guide, code of conduct,
  issue templates, and pull request template.

## Selected project: EFOR

[EFOR](https://github.com/Aanlu/EFOR) is a modular terminal file explorer in C
with a platform-agnostic core and a Win32 backend. It is the project where I
practice architecture, memory safety, and release engineering at the same time.

[![CI](https://github.com/Aanlu/EFOR/actions/workflows/ci.yml/badge.svg)](https://github.com/Aanlu/EFOR/actions/workflows/ci.yml)
![License](https://img.shields.io/github/license/Aanlu/EFOR)
![Language](https://img.shields.io/github/languages/top/Aanlu/EFOR)
![Last Commit](https://img.shields.io/github/last-commit/Aanlu/EFOR)

### What is implemented

- Blocking, event-driven console input with no busy-waiting loop.
- A custom command parser and executor: `:mkdir`, `:touch`, `:delete`,
  `:rename` and `:cd`, with visible confirmation for destructive commands.
- A footer that renders command results and `y/n` prompts from application
  state, instead of embedding rules in the renderer.
- Timestamped, append-only logging to `debug.log`.
- Seven automated tests covering paths, logger, parser, state, process
  lifecycle, input errors, and redirected stdin.
- CI on `windows-latest` that builds and tests both Debug and Release.
- Verified with MSVC and GCC/MinGW; both toolchains build with 7/7 tests passing.

### Engineering decisions worth noting

- [PR #5](https://github.com/Aanlu/EFOR/pull/5): event-driven core, logging and
  input fixes delivered as a traceable merge commit.
- [PR #16](https://github.com/Aanlu/EFOR/pull/16): removed GCC
  `-Werror=format-truncation` failures by bounding copies explicitly.
- [PR #18](https://github.com/Aanlu/EFOR/pull/18): completed the English UI
  and updated the tests and documentation with it.
- Issues, labels, milestones and comments are used as a real project record,
  not just as a checklist.

## More public work

- [Compilador](https://github.com/Aanlu/Compilador) — C++/GTK project built
  around the phases of a compiler.
- [AnalizadorS](https://github.com/Aanlu/AnalizadorS) — Java analyzer project.
- [Admin_Sistemas](https://github.com/Aanlu/Admin_Sistemas) — PowerShell
  system-administration work; one of my most-starred repositories.
- [AndroidNativo_Praticas](https://github.com/Aanlu/AndroidNativo_Praticas) —
  Kotlin Android practice.
- [bayes](https://github.com/Aanlu/bayes) and
  [PaginaML](https://github.com/Aanlu/PaginaML) — JavaScript explorations
  around machine-learning ideas.
- [WebApiVentas](https://github.com/Aanlu/WebApiVentas) — C# ASP.NET Core Web
  API with controllers, models, socket services and SQL Server access.
- [Painturillo_Game](https://github.com/Aanlu/Painturillo_Game) — multiplayer
  drawing game with Node.js, Express and Socket.io.

## Skills demonstrated

**Languages and tools**
C99, C++, C#, Java, Python, Kotlin, Bash, PowerShell, ASP.NET Core, Node.js,
Express, Socket.io, CMake, Ninja, MSVC, GCC/MinGW, CTest, Git, GitHub Actions,
Docker, GTK.

**Systems and infrastructure**
Win32 API, Windows Server, Ubuntu Server, DNS, DHCP, FTP/FTPS, mobile profiles,
MFA/OTP token flows, Android + Arduino Bluetooth integrations.

**Practices**
Modular design, platform abstraction, memory-safe string handling, state
machines, unit and integration testing, CI, documentation, issue-driven
development, clean commit history.

## How I work

1. Write a focused issue with acceptance criteria before changing code.
2. Work on one branch and one pull request per issue.
3. Keep commits small and explain the reason in the body.
4. Run build and tests before marking a PR ready.
5. Update documentation in the same change when behavior changes.

## Currently learning

- `ENABLE_WINDOW_INPUT` and reliable console resize handling.
- Dynamic, size-aware rendering with scroll and dirty flags.
- Command history with arrow keys.
- Release engineering: changelog, versioning and tagged pre-releases.

## Español

Soy estudiante de Ingeniería de Software en México. Me interesa la programación
de sistemas, la arquitectura de software y las herramientas que hacen que un
proyecto sea mantenible. En [EFOR](https://github.com/Aanlu/EFOR) practico C,
diseño modular, pruebas automáticas y un flujo de GitHub ordenado con issues,
PRs y milestones. También tengo proyectos públicos de compiladores, análisis,
administración de sistemas, Android, una API en C# y un juego multijugador con
Node.js.

## Let's connect

I am interested in systems programming, developer tooling, and infrastructure
work where correctness and clarity matter. Feel free to open an issue in EFOR
or reach out through email or LinkedIn.
