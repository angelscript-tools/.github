# AngelScript Tools

**[English](README.md)** | **[Español](README.es.md)**

[![Marketplace](https://vsmarketplacebadges.dev/version-short/Gaftherman.angelscript-gaftherman.svg)](https://marketplace.visualstudio.com/items?itemName=Gaftherman.angelscript-gaftherman)
[![Visual Studio Marketplace Installs](https://vsmarketplacebadges.dev/installs-short/Gaftherman.angelscript-gaftherman.svg)](https://marketplace.visualstudio.com/items?itemName=Gaftherman.angelscript-gaftherman)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![XERJ Corpus Hub contributor](https://img.shields.io/badge/XERJ%20Corpus%20Hub-contributor-1f6feb)](https://hub.xerj.org/contributors/Gaftherman)

Open-source tooling for [AngelScript](https://www.angelcode.com/angelscript/): editor support, a command-line runner, a debugger, a JIT compiler and AI agent skills.

Games and applications that embed AngelScript use it to run plugin and mod code. These projects give those scripts the tools other languages already have.

<p align="center"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-lsp/main/client/images/hover.gif" alt="Hover documentation on a method call in VS Code" width="720"></p>
<p align="center"><em>Hover over a method call to see its documentation.</em></p>

## Installation

- **Editor:** install [Angelscript](https://marketplace.visualstudio.com/items?itemName=Gaftherman.angelscript-gaftherman) from the VS Code Marketplace.
- **Terminal:** install the [CLI](https://github.com/angelscript-tools/angelscript-cli/releases) and run `angelscript hello.as`.
- **AI agents:** add the MCP server with `npx -y @angelscript-tools/mcp`, or install the skill and server together from [angelscript-agent-kit](https://github.com/angelscript-tools/angelscript-agent-kit) for Claude Code, Codex, Gemini CLI or Antigravity.

## Projects

| Project | What it does | Release |
| --- | --- | --- |
| [angelscript-lsp](https://github.com/angelscript-tools/angelscript-lsp) | Language server and VS Code extension: diagnostics, completion, hover, refactoring | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-lsp?label=) |
| [angelscript-cli](https://github.com/angelscript-tools/angelscript-cli) | Run AngelScript files from the terminal, like Python: `angelscript hello.as` | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-cli?label=) |
| [angelscript-dap](https://github.com/angelscript-tools/angelscript-dap) | Debug Adapter Protocol server: breakpoints, stepping, call stack, variables | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-dap?label=) |
| [angelscript-jit](https://github.com/angelscript-tools/angelscript-jit) | JIT compiler on MIR, 6 to 11 times faster than the interpreter on compute-heavy code | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-jit?label=) |
| [angelscript-engine](https://github.com/angelscript-tools/angelscript-engine) | Patched AngelScript SDK builds with SHA-256 pins, for AngelScript 2.20 to 2.39 | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-engine?label=) |
| [angelscript-mcp](https://github.com/angelscript-tools/angelscript-mcp) | MCP server: compile checks, symbol search and host API lookup for AI agents | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-mcp?label=) |
| [angelscript-agent-kit](https://github.com/angelscript-tools/angelscript-agent-kit) | Skill and one-step installs of the MCP server for Claude Code, Codex, Gemini CLI and Antigravity | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-agent-kit?label=) |
| [tree-sitter-angelscript](https://github.com/angelscript-tools/tree-sitter-angelscript) | Tree-sitter grammar for AngelScript | |
| [angelscript-api-dumper](https://github.com/angelscript-tools/angelscript-api-dumper) | Header-only library that writes `.as.predefined` stubs from a running engine | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-api-dumper?label=) |
| [angelscript-debugger-example](https://github.com/angelscript-tools/angelscript-debugger-example) | Template host that shows how to embed the debugger | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-debugger-example?label=) |
| [mir](https://github.com/angelscript-tools/mir) | MIR fork with the fixes the JIT needs | |

## Examples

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

## Support

Open an issue in the repository that fits the problem. Each repository has its own `CONTRIBUTING.md`.

## Related

| Project | Use |
| --- | --- |
| [AngelScript](https://www.angelcode.com/angelscript/) | The scripting language these projects target |
| [MIR](https://github.com/vnmakarov/mir) | The runtime the JIT builds on |

## Credits

| Project | License | Use |
| --- | --- | --- |
| [AngelScript](https://github.com/anjo76/angelscript) by Andreas Jönsson | zlib | The language and its runtime |
| [angelsea](https://github.com/asumagic/angelsea) by asumagic | BSD-2-Clause | The JIT this repository forks |
| [Relrin/tree-sitter-angelscript](https://github.com/Relrin/tree-sitter-angelscript) | BSD-3-Clause | The grammar this repository forks |
| [MIR](https://github.com/vnmakarov/mir) by Vladimir Makarov | MIT | Runtime code generator for the JIT |

## License

Each repository has its own license: MIT for most, BSD-2-Clause for angelscript-jit and BSD-3-Clause for tree-sitter-angelscript.
