# AngelScript Tools

**[English](README.md)** | **[Español](README.es.md)**

[![Marketplace](https://vsmarketplacebadges.dev/version-short/Gaftherman.angelscript-gaftherman.svg)](https://marketplace.visualstudio.com/items?itemName=Gaftherman.angelscript-gaftherman)
[![Visual Studio Marketplace Installs](https://vsmarketplacebadges.dev/installs-short/Gaftherman.angelscript-gaftherman.svg)](https://marketplace.visualstudio.com/items?itemName=Gaftherman.angelscript-gaftherman)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![XERJ Corpus Hub contributor](https://img.shields.io/badge/XERJ%20Corpus%20Hub-contributor-1f6feb)](https://hub.xerj.org/contributors/Gaftherman)

Herramientas de código abierto para [AngelScript](https://www.angelcode.com/angelscript/): soporte de editor, ejecución desde la línea de comandos, depurador, compilador JIT y skills para agentes de IA.

Los juegos y las aplicaciones que embeben AngelScript lo usan para ejecutar código de plugins y mods. Estos proyectos dan a esos scripts las herramientas que otros lenguajes ya tienen.

<p align="center"><img src="https://raw.githubusercontent.com/angelscript-tools/angelscript-lsp/main/client/images/hover.gif" alt="Documentación al pasar el cursor sobre una llamada a un método en VS Code" width="720"></p>
<p align="center"><em>Pasa el cursor sobre una llamada a un método para ver su documentación.</em></p>

## Instalación

- **Editor:** instala [Angelscript](https://marketplace.visualstudio.com/items?itemName=Gaftherman.angelscript-gaftherman) desde el Marketplace de VS Code.
- **Terminal:** instala el [CLI](https://github.com/angelscript-tools/angelscript-cli/releases) y ejecuta `angelscript hello.as`.
- **Agentes de IA:** añade el servidor MCP con `npx -y @angelscript-tools/mcp`, o instala la skill y el servidor juntos desde [angelscript-agent-kit](https://github.com/angelscript-tools/angelscript-agent-kit) para Claude Code, Codex, Gemini CLI o Antigravity.

## Proyectos

| Proyecto | Qué hace | Versión |
| --- | --- | --- |
| [angelscript-lsp](https://github.com/angelscript-tools/angelscript-lsp) | Servidor de lenguaje y extensión de VS Code: diagnósticos, autocompletado, hover, refactorización | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-lsp?label=) |
| [angelscript-cli](https://github.com/angelscript-tools/angelscript-cli) | Ejecuta archivos AngelScript desde el terminal, como Python: `angelscript hello.as` | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-cli?label=) |
| [angelscript-dap](https://github.com/angelscript-tools/angelscript-dap) | Servidor Debug Adapter Protocol: breakpoints, paso a paso, pila de llamadas, variables | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-dap?label=) |
| [angelscript-jit](https://github.com/angelscript-tools/angelscript-jit) | Compilador JIT sobre MIR, de 6 a 11 veces más rápido que el intérprete en código con mucho cálculo | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-jit?label=) |
| [angelscript-engine](https://github.com/angelscript-tools/angelscript-engine) | Compilaciones parcheadas del SDK de AngelScript con SHA-256 fijados, de AngelScript 2.20 a 2.39 | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-engine?label=) |
| [angelscript-mcp](https://github.com/angelscript-tools/angelscript-mcp) | Servidor MCP: comprobación de compilación, búsqueda de símbolos y consulta de la API del anfitrión para agentes de IA | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-mcp?label=) |
| [angelscript-agent-kit](https://github.com/angelscript-tools/angelscript-agent-kit) | Skill e instalaciones en un paso del servidor MCP para Claude Code, Codex, Gemini CLI y Antigravity | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-agent-kit?label=) |
| [tree-sitter-angelscript](https://github.com/angelscript-tools/tree-sitter-angelscript) | Gramática tree-sitter para AngelScript | |
| [angelscript-api-dumper](https://github.com/angelscript-tools/angelscript-api-dumper) | Biblioteca de solo cabeceras que escribe stubs `.as.predefined` desde un motor en ejecución | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-api-dumper?label=) |
| [angelscript-debugger-example](https://github.com/angelscript-tools/angelscript-debugger-example) | Plantilla de host que muestra cómo integrar el depurador | ![release](https://img.shields.io/github/v/release/angelscript-tools/angelscript-debugger-example?label=) |
| [mir](https://github.com/angelscript-tools/mir) | Fork de MIR con las correcciones que necesita el JIT | |

## Ejemplos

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

## Soporte

Abre un issue en el repositorio que corresponda al problema. Cada repositorio tiene su propio `CONTRIBUTING.md`.

## Relacionados

| Proyecto | Uso |
| --- | --- |
| [AngelScript](https://www.angelcode.com/angelscript/) | El lenguaje de scripting al que apuntan estos proyectos |
| [MIR](https://github.com/vnmakarov/mir) | El runtime sobre el que se construye el JIT |

## Créditos

| Proyecto | Licencia | Uso |
| --- | --- | --- |
| [AngelScript](https://github.com/anjo76/angelscript) de Andreas Jönsson | zlib | El lenguaje y su runtime |
| [angelsea](https://github.com/asumagic/angelsea) de asumagic | BSD-2-Clause | El JIT del que parte este repositorio |
| [Relrin/tree-sitter-angelscript](https://github.com/Relrin/tree-sitter-angelscript) | BSD-3-Clause | La gramática de la que parte este repositorio |
| [MIR](https://github.com/vnmakarov/mir) de Vladimir Makarov | MIT | Generador de código del JIT |

## Licencia

Cada repositorio tiene su propia licencia: MIT en la mayoría, BSD-2-Clause en angelscript-jit y BSD-3-Clause en tree-sitter-angelscript.
