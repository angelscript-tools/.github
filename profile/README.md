<h1 align="center">AngelScript Tools</h1>

<p align="center">Open-source tooling for <a href="https://www.angelcode.com/angelscript/">AngelScript</a>: editor support, a command-line runner, a debugger, a JIT compiler and AI agent skills.</p>

<p align="center"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-lsp/main/client/images/hover.gif" alt="Hover documentation on a method call in VS Code" width="720"></p>
<p align="center"><em>Hover over a method call in VS Code to see its documentation.</em></p>

**English** | [Español](https://github.com/angelscript-tools/.github/blob/main/profile/README.es.md)

## Projects

| Project | What it does | Release |
| --- | --- | --- |
| [angelscript-lsp](https://github.com/angelscript-tools/angelscript-lsp) | Language server and VS Code extension: diagnostics, completion, hover, refactoring | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-lsp?label=) |
| [angelscript-cli](https://github.com/angelscript-tools/angelscript-cli) | Run AngelScript files from the terminal, like Python: `angelscript hello.as` | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-cli?label=) |
| [angelscript-dap](https://github.com/angelscript-tools/angelscript-dap) | Debug Adapter Protocol server: breakpoints, stepping, call stack, variables | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-dap?label=) |
| [angelscript-jit](https://github.com/angelscript-tools/angelscript-jit) | JIT compiler on MIR, 6 to 11 times faster than the interpreter on compute-heavy code | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-jit?label=) |
| [angelscript-engine](https://github.com/angelscript-tools/angelscript-engine) | Patched AngelScript SDK builds with SHA-256 pins, for AngelScript 2.20 to 2.39 | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-engine?label=) |
| [angelscript-agent-kit](https://github.com/angelscript-tools/angelscript-agent-kit) | Skill and MCP configuration so AI agents read, write and validate AngelScript | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-agent-kit?label=) |
| [tree-sitter-angelscript](https://github.com/angelscript-tools/tree-sitter-angelscript) | Tree-sitter grammar for AngelScript | |
| [angelscript-debugger-example](https://github.com/angelscript-tools/angelscript-debugger-example) | Template host that shows how to embed the debugger | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-debugger-example?label=) |

## See it work

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/angelscript-tools/angelscript-lsp"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-lsp/main/client/images/diagnostics.gif" alt="Diagnostics in VS Code" width="360"></a><br>
      <sub><b>Editor</b>: errors as you type</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/angelscript-tools/angelscript-cli"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-cli/main/docs/images/vscode-run.gif" alt="Running a script from the terminal" width="360"></a><br>
      <sub><b>CLI</b>: run a script from the terminal</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/angelscript-tools/angelscript-dap"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-dap/main/docs/images/debugger-cli.gif" alt="VS Code attached to a running script" width="360"></a><br>
      <sub><b>Debugger</b>: attach VS Code to a script</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/angelscript-tools/angelscript-lsp"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-lsp/main/client/images/autocomplete.gif" alt="Autocomplete in VS Code" width="360"></a><br>
      <sub><b>Editor</b>: completion from your host API</sub>
    </td>
  </tr>
</table>

## Quick start

- **Editor:** install [Angelscript](https://marketplace.visualstudio.com/items?itemName=Gaftherman.angelscript-gaftherman) from the VS Code Marketplace.
- **Terminal:** install the [CLI](https://github.com/angelscript-tools/angelscript-cli/releases) and run `angelscript hello.as`.
- **AI agents:** in Claude Code, run `/plugin marketplace add angelscript-tools/angelscript-agent-kit`.

## Contributing

Each repository has its own `CONTRIBUTING.md`. Open an issue in the repository that fits the problem.

## Credits

[AngelScript](https://github.com/anjo76/angelscript) is by Andreas Jönsson (zlib license). Each repository lists its own license and third-party notices.
