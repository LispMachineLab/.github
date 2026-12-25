<p align="center"><img src="lispm-lambda-rainbow.png" alt="LispM logo" width="120" /></p>

<h3 align="center">LispM: a Lisp Machine for agents</h3>

The Lisp Machine was an environment where everything was a live Lisp object, and the editor and the system were one. Back then its inhabitants were programs. Emacs kept that way of working, if not the machine; LispM makes room in it for agents. They run inside Emacs rather than beside it: their conversations are org documents that are also their context, their tools are Elisp functions, their approvals org TODO states, and their memory org files under git.

LispM is split into focused repositories under the top-level umbrella **[lispm](https://github.com/LispMachineLab/lispm)**:

- **[lispm](https://github.com/LispMachineLab/lispm)**: top-level umbrella, release manifest (`components.eld`), and entry point.
- **[lispm-agent](https://github.com/LispMachineLab/lispm-agent)**: AI agents that run inside Emacs, with org conversations, Elisp/MCP tools, skills, and multi-agent messaging.
- **[lispm-desktop](https://github.com/LispMachineLab/lispm-desktop)**: Emacs laid out as a classic-style desktop (Symbolics Open Genera, Mac OS 9 Platinum/Dracula, Windows 3.2), ready from the first start.
- **[lispm-kernel](https://github.com/LispMachineLab/lispm-kernel)**: Common Lisp (SBCL) background runtime kernel and core primitives (`lispm-exec`, `lispm-local-http`, and `lispm-websocket`).
- **[lispm-auth](https://github.com/LispMachineLab/lispm-auth)**: encrypted credential store for LispM.
- **[lispm-security](https://github.com/LispMachineLab/lispm-security)**: static analysis, tool pinning, and OSV security checks for LispM.
- **[lispm-ui](https://github.com/LispMachineLab/lispm-ui)**: pure UI and SDK layer (controls, forms, OS look skins, `lispm-kit`, `lispm-prebuilt`, and `lispm-llm-provider`).
- **[lispm-store](https://github.com/LispMachineLab/lispm-store)**: the App Store catalog of standalone Emacs applications, roles, and skills (including **[lispm-browser](https://github.com/LispMachineLab/lispm-browser)**, **[lispm-remote](https://github.com/LispMachineLab/lispm-remote)**, **[lispm-writingwell](https://github.com/LispMachineLab/lispm-writingwell)**, and **[lispm-mail](https://github.com/LispMachineLab/lispm-mail)**).

Each layer stands on its own. LispM Desktop brings them together, with agents in its sidebar and apps installable from the App Store.

**Get LispM on macOS (Apple Silicon) or GNU/Linux (Debian 12/13, Ubuntu 22.04/24.04).** Open Terminal and paste:

```sh
curl -fsSL https://lispm.ai/install.sh | sh
```

Everything stays in `~/.lispm` and never touches your `~/.emacs.d`. Run the line again to update ([what it does](https://github.com/LispMachineLab/lispm-desktop/blob/main/install.sh)).

**Already use Emacs?** Run LispM Desktop in your own Emacs 30.1 or later, which installs its dependencies on first start:

```sh
git clone https://github.com/LispMachineLab/lispm-desktop ~/.lispm/lispm-desktop
emacs --init-directory ~/.lispm/lispm-desktop
```

Or install `lispm-agent` directly in your existing `~/.emacs.d/init.el` (see [lispm-agent](https://github.com/LispMachineLab/lispm-agent#installation)).

All core repositories are free software, under the GNU AGPL, version 3 or later. Visit [lispm.ai](https://lispm.ai/).
