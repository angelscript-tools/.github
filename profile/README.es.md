<h1 align="center">AngelScript Tools</h1>

<p align="center">Herramientas de código abierto para <a href="https://www.angelcode.com/angelscript/">AngelScript</a>: soporte de editor, ejecución desde la línea de comandos, depurador, compilador JIT y skills para agentes de IA.</p>

<p align="center"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-lsp/main/client/images/hover.gif" alt="Documentación al pasar el cursor sobre una llamada a un método en VS Code" width="720"></p>
<p align="center"><em>Pasa el cursor sobre una llamada a un método en VS Code para ver su documentación.</em></p>

[English](https://github.com/angelscript-tools/.github/blob/main/profile/README.md) | **Español**

## Proyectos

| Proyecto | Qué hace | Versión |
| --- | --- | --- |
| [angelscript-lsp](https://github.com/angelscript-tools/angelscript-lsp) | Servidor de lenguaje y extensión de VS Code: diagnósticos, autocompletado, hover, refactorización | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-lsp?label=) |
| [angelscript-cli](https://github.com/angelscript-tools/angelscript-cli) | Ejecuta archivos AngelScript desde el terminal, como Python: `angelscript hello.as` | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-cli?label=) |
| [angelscript-dap](https://github.com/angelscript-tools/angelscript-dap) | Servidor Debug Adapter Protocol: breakpoints, paso a paso, pila de llamadas, variables | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-dap?label=) |
| [angelscript-jit](https://github.com/angelscript-tools/angelscript-jit) | Compilador JIT sobre MIR, de 6 a 11 veces más rápido que el intérprete en código con mucho cálculo | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-jit?label=) |
| [angelscript-engine](https://github.com/angelscript-tools/angelscript-engine) | Compilaciones parcheadas del SDK de AngelScript con SHA-256 fijados, de AngelScript 2.20 a 2.39 | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-engine?label=) |
| [angelscript-agent-kit](https://github.com/angelscript-tools/angelscript-agent-kit) | Skill y configuración MCP para que los agentes de IA lean, escriban y validen AngelScript | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-agent-kit?label=) |
| [tree-sitter-angelscript](https://github.com/angelscript-tools/tree-sitter-angelscript) | Gramática tree-sitter para AngelScript | |
| [angelscript-debugger-example](https://github.com/angelscript-tools/angelscript-debugger-example) | Plantilla de host que muestra cómo integrar el depurador | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-debugger-example?label=) |

## Míralo funcionar

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/angelscript-tools/angelscript-lsp"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-lsp/main/client/images/diagnostics.gif" alt="Diagnósticos en VS Code" width="360"></a><br>
      <sub><b>Editor</b>: errores mientras escribes</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/angelscript-tools/angelscript-cli"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-cli/main/docs/images/vscode-run.gif" alt="Ejecución de un script desde el terminal" width="360"></a><br>
      <sub><b>CLI</b>: ejecuta un script desde el terminal</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/angelscript-tools/angelscript-dap"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-dap/main/docs/images/debugger-cli.gif" alt="VS Code conectado a un script en ejecución" width="360"></a><br>
      <sub><b>Depurador</b>: conecta VS Code a un script</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/angelscript-tools/angelscript-lsp"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-lsp/main/client/images/autocomplete.gif" alt="Autocompletado en VS Code" width="360"></a><br>
      <sub><b>Editor</b>: autocompletado desde la API de tu host</sub>
    </td>
  </tr>
</table>

## Inicio rápido

- **Editor:** instala [Angelscript](https://marketplace.visualstudio.com/items?itemName=Gaftherman.angelscript-gaftherman) desde el Marketplace de VS Code.
- **Terminal:** instala el [CLI](https://github.com/angelscript-tools/angelscript-cli/releases) y ejecuta `angelscript hello.as`.
- **Agentes de IA:** en Claude Code, ejecuta `/plugin marketplace add angelscript-tools/angelscript-agent-kit`.

## Contribuir

Cada repositorio tiene su propio `CONTRIBUTING.md`. Abre un issue en el repositorio que corresponda al problema.

## Créditos

[AngelScript](https://github.com/anjo76/angelscript) es de Andreas Jönsson (licencia zlib). Cada repositorio indica su licencia y sus avisos de terceros.
