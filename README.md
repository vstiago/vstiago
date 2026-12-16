# Tiago Vieira da Silva (`vstiago`) — Ecossistema Aberto BR

Infraestrutura cívica open-source (**MIT**) para o Brasil: **compilar legislação complexa e dados públicos oficiais uma única vez → executar de forma determinística, gratuita, offline-first e Zero-PII (privacidade por design)**.

> **Portal do Cidadão:** [vstiago.github.io](https://vstiago.github.io/) · **Hub Dev & MCP:** [vstiago.github.io/dev](https://vstiago.github.io/dev/) · **Índice para IA (`llms.txt`):** [vstiago.github.io/llms.txt](https://vstiago.github.io/llms.txt)

---

## Ecossistema Civic Tech (Brasil)

| Projeto | Categoria & Público-Alvo | Web App (Navegador) | MCP / CLI (`uvx`) | Versão & Vigência dos Dados |
|---|---|---|---|---|
| **[`direitos-br`](https://github.com/vstiago/direitos-br)** | **Cidadão, Trabalho & Renda** — Trabalhadores CLT/domésticos, famílias CadÚnico, beneficiários INSS, consumidores, usuários SUS e contribuintes | [vstiago.github.io/direitos-br](https://vstiago.github.io/direitos-br/) | `uvx direitos-br serve` *(55+2 tools MCP, 7 domínios, 63 rotas REST)* | PyPI `0.25.0` · Tabelas TOML `2026-01`, `2026-10` e `2027-01` (prov.) |
| **[`mei-br`](https://github.com/vstiago/mei-br)** | **Empreendedorismo & Tributos** — MEIs, profissionais autônomos e Microempresas (Simples Nacional) | [vstiago.github.io/mei-br](https://vstiago.github.io/mei-br/) | `uvx mei-br serve` *(26 tools MCP, 4 prompts, 4 resources, REST)* | PyPI `0.11.0` · TOML `2026-10`, `2027-01`/`2028-01` (LC 238/2026 prov.) + PNCP 6h |
| **[`atlas-risco-br`](https://github.com/vstiago/atlas-risco-br)** | **Dados Públicos, Clima & Risco** — Cidadãos, Defesa Civil, pesquisadores e agentes de campo nos 5.573 municípios | [vstiago.github.io/atlas-risco-br](https://vstiago.github.io/atlas-risco-br/) | `uvx atlas-risco-br` / `uvx --from atlas-risco-br risco status` *(6 tools MCP)* | PyPI `0.2.1` · GeoParquet `data-v2026.12.06` (27 UFs) + alertas 3h |
| **[`estudante-br`](https://github.com/vstiago/estudante-br)** | **Educação & Estudantes** — Vestibulandos (SISU/ENEM), técnico (IF/ETEC), EJA, educação básica (181 mil escolas/IDEB), universitários (FIES/PNAES), redação ENEM, simulados/SM-2 e estágio/aprendiz | [vstiago.github.io/estudante-br](https://vstiago.github.io/estudante-br/) | `uvx estudante-br serve` *(24 tools MCP, 5 resources, 7 prompts, WebMCP, CLI)* | PyPI `0.7.1` · TOML `2026-12` / `2027-01` (prov.) + SISU, CNCT & Escolas/IDEB |

---

## Garantias Arquiteturais Compartilhadas

- **Execução Offline-First & Local-First:** as ferramentas web rodam 100% no navegador (Vanilla JS / PWA ou MapLibre + PMTiles + DuckDB-Wasm), sem backend obrigatório, sem cookies e sem trackers. No desktop/servidor, os pacotes Python executam localmente via `uvx` ou `uv tool`.
- **Matemática Determinística & Citada:** cálculos financeiros, trabalhistas e tributários usam aritmética exata (`Decimal` em Python e `BigInt` em centavos no JS) com paridade verificada por testes automatizados em CI e citação da norma legal correspondente.
- **Privacidade Zero-PII (LGPD by design):** os modelos Pydantic v2 aplicam `extra="forbid"` e rejeitam explicitamente identificadores pessoais (`CPF`, `CNPJ`, `NIS`, `CNS`, `RG`, chaves Pix, números de matrícula ou boletim). No `mei-br`, importadores de `.ofx`/`.csv` e XML descartam PII em memória antes da auditoria; no `atlas-risco-br`, coordenadas e CEPs são cruzados localmente e consultas de clima ao vivo usam apenas o centróide IBGE do município.
- **Fontes Oficiais & Reprodutibilidade:** parâmetros normativos versionados por vigência em TOML (`MDS`, `INSS`, `MTE`, `RFB/CGSN`, `BCB`, `MEC/CAPES`, `MS/ANVISA/CNES`, `DPU`, `ANAC/ANEEL/ANATEL/ANS/ANTT`) e camadas geoespaciais com verificação SHA-256 (`IBGE`, `SGB/CPRM`, `CEMADEN`, `ANA`, `ANM`, `MIDR/S2iD`, `AdaptaBrasil`, `INMET`, `INPE`).

> **Nota informativa e de segurança:** todas as ferramentas têm caráter informativo e educacional. Os resultados não substituem análise oficial de órgãos públicos (CRAS, INSS, Receita Federal, MTE, MEC). Em situações de emergência climática ou geológica, acione imediatamente a **Defesa Civil (199)**, o **Corpo de Bombeiros (193)** ou o **SAMU (192)**.

---

## Como Conectar os Servidores MCP

Os **quatro servidores cívicos publicados no PyPI** seguem o protocolo **Model Context Protocol (MCP)** em modo somente-leitura (`readOnlyHint=True`) via `stdio`, sem necessidade de chaves de API.

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "direitos-br": {
      "command": "uvx",
      "args": ["direitos-br", "serve"]
    },
    "mei-br": {
      "command": "uvx",
      "args": ["mei-br", "serve"]
    },
    "atlas-risco-br": {
      "command": "uvx",
      "args": ["atlas-risco-br"]
    },
    "estudante-br": {
      "command": "uvx",
      "args": ["estudante-br", "serve"]
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "direitos-br": {
      "type": "stdio",
      "command": "uvx",
      "args": ["direitos-br", "serve"]
    },
    "mei-br": {
      "type": "stdio",
      "command": "uvx",
      "args": ["mei-br", "serve"]
    },
    "atlas-risco-br": {
      "type": "stdio",
      "command": "uvx",
      "args": ["atlas-risco-br"]
    },
    "estudante-br": {
      "type": "stdio",
      "command": "uvx",
      "args": ["estudante-br", "serve"]
    }
  }
}
```

### Cursor (`.cursor/mcp.json` ou `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "direitos-br": {
      "command": "uvx",
      "args": ["direitos-br", "serve"]
    },
    "mei-br": {
      "command": "uvx",
      "args": ["mei-br", "serve"]
    },
    "atlas-risco-br": {
      "command": "uvx",
      "args": ["atlas-risco-br"]
    },
    "estudante-br": {
      "command": "uvx",
      "args": ["estudante-br", "serve"]
    }
  }
}
```

### Claude Code & Ajustes Operacionais

```bash
# Registro rápido no Claude Code
claude mcp add direitos-br -- uvx direitos-br serve
claude mcp add mei-br -- uvx mei-br serve
claude mcp add atlas-risco-br -- uvx atlas-risco-br
claude mcp add estudante-br -- uvx estudante-br serve
```

- **Reduzir janela de contexto no `direitos-br`:** filtre por domínio passando `"--domains", "social,trabalho"` em `"args"` (opções: `social`, `trabalho`, `consumidor`, `saude`, `financeiro`, `tributario`, `justica`; liste com `uvx --from direitos-br direitos-br-mcp --list-domains`).
- **Modo estritamente offline no `atlas-risco-br`:** baixe os pacotes estaduais uma vez (`risco dados baixar --nacional --uf RJ`) e adicione `"env": {"ATLAS_RISCO_OFFLINE": "1"}` na configuração do servidor MCP.

---

## Outros Projetos & Contribuições Open-Source

| Projeto / Repositório | Categoria | Descrição & Acesso |
|---|---|---|
| **[`vice`](https://github.com/vstiago/vice)** (`v0.3.0`) | **Ferramentas de Dev / MCP** | Compiler Explorer local-first para Vim e Neovim (C/C++, LLVM IR/MCA, WebAssembly, Python bytecode/AST, SQLite VDBE, Java, Rust, Zig, Go). Stdlib-only Python 3.11+ com servidor MCP local (`vice mcp`, 6 tools). |
| **[`cs-pokedex`](https://github.com/vstiago/cs-pokedex)** | **Arquivo Histórico / Web** | Preservação 100% estática no navegador da CaracaSoft PokéDex (Geração Advance, Delphi 2002–2009): 386 Pokémon, 355 golpes e 401 sprites em [vstiago.github.io/cs-pokedex](https://vstiago.github.io/cs-pokedex/). |
| **[`ipea/geobr#456`](https://github.com/ipea/geobr/pull/456)** | **Contribuição Upstream** | Correção/aviso sobre municípios duplicados em regiões metropolitanas em `read_metro_area()` (fork [`vstiago/geobr`](https://github.com/vstiago/geobr)). |
| **[`awesome-mcp-brasil`](https://github.com/ciro-maciel/awesome-mcp-brasil)** | **Contribuição Upstream** | Inclusão de ferramentas cívicas brasileiras no diretório curado de servidores MCP (fork [`vstiago/awesome-mcp-brasil`](https://github.com/vstiago/awesome-mcp-brasil)). |

<details>
<summary>Repositórios históricos e forks de pesquisa no ecossistema BR</summary>

- **Forks com branches de contribuição/pesquisa:** [`mcp-brasil`](https://github.com/vstiago/mcp-brasil), [`querido-diario-data-processing`](https://github.com/vstiago/querido-diario-data-processing), [`agrobr-mcp`](https://github.com/vstiago/agrobr-mcp).
- **Repositórios educacionais/arquivo (2021):** [`redi`](https://github.com/vstiago/redi) (exemplos Python para o curso ReDI) e [`gomoku`](https://github.com/vstiago/gomoku) (servidor Python para bots cinco-em-linha).

</details>

---

## English Summary

**Ecossistema Aberto BR** is a suite of **MIT-licensed, deterministic, offline-first, and Zero-PII Brazilian civic-tech tools** built around a shared design thesis: compile complex federal legislation and public geospatial datasets once into versioned schemas (TOML / GeoParquet 1.1), then run exact calculations (`Decimal` / `BigInt`) locally in the browser, CLI, or **Model Context Protocol (MCP)** servers.

- **Published on PyPI & Official MCP Registry:**
  - [`direitos-br`](https://github.com/vstiago/direitos-br) (`v0.25.0` · [Web App](https://vstiago.github.io/direitos-br/)) — 46 web calculators & 55+2 domain-scoped MCP tools covering Brazilian social benefits, CLT/domestic labor, INSS pensions, housing, consumer law, SUS health, banking/Pix MED, tax, and access to justice (`uvx direitos-br serve`).
  - [`mei-br`](https://github.com/vstiago/mei-br) (`v0.11.0` · [Web App](https://vstiago.github.io/mei-br/)) — 26 deterministic tools, client-side `.ofx`/`.csv`/XML cash ledger & validator, and public procurement PNCP radar for Brazilian MEIs & Microenterprises (`uvx mei-br serve`).
  - [`atlas-risco-br`](https://github.com/vstiago/atlas-risco-br) (`v0.2.1` · [Web Map](https://vstiago.github.io/atlas-risco-br/)) — Local-first climate & disaster risk engine across all 5,573 Brazilian municipalities (`GeoParquet 1.1` / `DuckDB` / `PMTiles` / `DuckDB-Wasm` + CEMADEN/INMET alerts, `uvx atlas-risco-br`).
  - [`estudante-br`](https://github.com/vstiago/estudante-br) (`v0.7.1` · [Web App](https://vstiago.github.io/estudante-br/)) — 16 offline PWA modules, 24 MCP tools, 5 MCP resources, 7 prompts, and WebMCP (`navigator.modelContext`) covering SISU Multi-ENEM (6,863 offers), Law 14.723/2023 quotas, FIES, PNAES/scholarships, technical courses (17,461 CNCT offers / IF / ETEC), ENEM essay evaluation, study mocks & SM-2 flashcards, EJA/ENCCEJA, attendance & Pé-de-Meia, basic education & 181,065 schools (IDEB), AEE, school supplies, internships, apprenticeships, and CIE/DNE half-price (`uvx estudante-br serve`).
- **Dev Tooling:**
  - [`vice`](https://github.com/vstiago/vice) (`v0.3.0`) — Local-first, stdlib-only Compiler Explorer for Vim/Neovim with an MCP stdio server (`vice mcp`).
- **Discovery & AI Indexing:** Citizen Portal at [vstiago.github.io](https://vstiago.github.io/) · Developer & MCP Hub at [vstiago.github.io/dev](https://vstiago.github.io/dev/) · Machine-readable index at [vstiago.github.io/llms.txt](https://vstiago.github.io/llms.txt).
