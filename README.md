# Tiago Vieira da Silva (`vstiago`) — Ecossistema Aberto BR

Infraestrutura cívica open-source (**MIT**) para o Brasil: **compilar legislação complexa e dados públicos oficiais uma única vez → executar de forma determinística, gratuita, offline-first e Zero-PII (privacidade por design)**.

> **Portal do Cidadão:** [vstiago.github.io](https://vstiago.github.io/) · **Hub Dev & MCP:** [vstiago.github.io/dev](https://vstiago.github.io/dev/) · **Índice para IA (`llms.txt`):** [vstiago.github.io/llms.txt](https://vstiago.github.io/llms.txt)

---

## Ecossistema Civic Tech (Brasil)

| Projeto | Categoria & Público-Alvo | Web App (Navegador) | MCP / CLI (`uvx`) | Versão & Vigência dos Dados |
|---|---|---|---|---|
| **[`direitos-br`](https://github.com/vstiago/direitos-br)** | **Cidadão, Trabalho & Renda** — Trabalhadores CLT/domésticos, famílias CadÚnico, beneficiários INSS, consumidores, usuários SUS e contribuintes | [vstiago.github.io/direitos-br](https://vstiago.github.io/direitos-br/) | `uvx direitos-br serve` *(55+2 tools MCP, 7 domínios, 63 rotas REST)* | PyPI `0.25.0` · Tabelas TOML `2026-01`, `2026-10` e `2027-01` (prov.) |
| **[`mei-br`](https://github.com/vstiago/mei-br)** | **Empreendedorismo & Tributos** — MEIs, profissionais autônomos e Microempresas (Simples Nacional, comércio exterior e compras públicas) | [vstiago.github.io/mei-br](https://vstiago.github.io/mei-br/) | `uvx mei-br serve` *(28 tools MCP, 4 prompts, 5 resources, REST)* | PyPI `0.13.0` · TOML `2026-10`, `2027-01`/`2028-01` (LC 238/2026 prov.) + PNCP 6h |
| **[`estudante-br`](https://github.com/vstiago/estudante-br)** | **Educação & Estudantes** — Vestibulandos (SISU/ENEM fora do SISU/ProUni/seriados/olimpíadas), técnico (IF/ETEC), EJA, educação básica (181 mil escolas/IDEB, creche/PNATE), graduação (FIES/PNAES, CR/IRA, ABNT), pós (CAPES/Sucupira), redação, TRI/`.ics` e estágio/aprendiz | [vstiago.github.io/estudante-br](https://vstiago.github.io/estudante-br/) | `uvx estudante-br serve` *(41 tools MCP, 5 resources, 7 prompts, WebMCP, CLI)* | PyPI `0.14.0` · TOML `2026-12` / `2027-01` (SM `Dec. 13.219/2026`) + SISU, CNCT, Sucupira & Escolas/IDEB |
| **[`saude-br`](https://github.com/vstiago/saude-br)** | **Saúde Pública, Medicamentos & Planos** — Acesso não médico ao SUS, preços CMED/ANVISA, Farmácia Popular (41 itens), receitas/controlados, TFD, OPM/SIGTAP, CONITEC/PCDT, importação PF, planos ANS (Rol TUSS/DUT e operadoras), vacinas PNI 2026 e direitos do paciente | [vstiago.github.io/saude-br](https://vstiago.github.io/saude-br/) | `uvx saude-br mcp` *(30 tools MCP, 5 resources, 4 prompts, WebMCP, CLI)* | PyPI `0.9.2` · 32 módulos PWA (5 categorias) · TOML `2026-10` / `2027-01` + ANVISA/CMED/CNES/PFPB/Rol ANS/OPM/CONITEC/PNI |
| **[`campo-br`](https://github.com/vstiago/campo-br)** | **Produtor Rural, Crédito & Campo** — Agricultura familiar, médio produtor, extensão rural e contabilidade do campo (Raio-X v2, ZARC 2026/27, FUNRURAL, Reforma 2027, Plano Safra, PROAGRO, Garantia-Safra, ITR/VTN 2026, IRPF/LCDPR, INSS, Trabalho Rural, PNAE 45%/PAA, PGPM/PGPAF, Contratos Agrários, PF vs. PJ Rural, Renegociação, Romaneio de Grãos, Pastagem/ITR, Boi Gordo, Leite, Calagem, Semeadura, Calibração, Medidas Agrárias, Energia/Irrigação e Delta-T 72h) | [vstiago.github.io/campo-br](https://vstiago.github.io/campo-br/) | `uvx campo-br serve` *(26 tools MCP, 7 prompts, 5 resources, WebMCP, CLI)* | PyPI `0.7.0` · 26 módulos PWA · TOML `2026-12` / `2027-01` (SM `Dec. 13.219/2026`; pend. IN RFB/STF) + 5.573 municípios / ZARC / SISSER / VTN 2026 / PNCP |
| **[`atlas-risco-br`](https://github.com/vstiago/atlas-risco-br)** | **Dados Públicos, Clima & Risco** — Cidadãos, Defesa Civil, pesquisadores e agentes de campo nos 5.573 municípios | [vstiago.github.io/atlas-risco-br](https://vstiago.github.io/atlas-risco-br/) | `uvx atlas-risco-br` / `uvx --from atlas-risco-br risco status` *(6 tools MCP)* | PyPI `0.2.1` · GeoParquet `data-v2026.12.06` (27 UFs) + alertas 3h |

> **Destaques normativos — Virada 2026→2027 (SM 2027 fixado pelo Decreto nº 13.219/2026; demais itens provisórios onde pendentes de norma/decisão):**
> - **`direitos-br`:** salário mínimo de **R$ 1.743,00** (Decreto nº 13.219/2026; demais parâmetros `2027-01` como INSS/LOA/faixas do Seguro-Desemprego seguem provisórios), **teto de renda oficial do Abono Salarial 2027** (**R$ 2.874,00**, MTE 09/12/2026; benefício máx. 1 SM), notas anti-desinformação do Bolsa Família e calendário `.ics` 2027.
> - **`mei-br`:** **28 ferramentas e 28 tools MCP (`0.13.0`)** — fechamento mensal **NF PF 2027** no Livro-Caixa e calendário `.ics` (com **DASN-SIMEI ano-base 2027** entregue em 2028+), **Importação de Produtos** (`RTS/Importa Fácil` vs. `DUIMP` formal + catálogo NCM offline) e **Exportação de Produtos** (`Exporta Fácil` vs. `DU-E`), **Res. CGSN nº 140/2018** alterada pela **nº 196/2026** (6ª faixa do Simples e fim do Regime de Caixa, `art. 144-C`), **Res. Senado nº 61/2026** (CBS de referência `10,5%` → efetiva `10,4%` com redutor de `0,1 p.p.` da LC nº 214/2025, `art. 347` + IBS teste `0,1%`; **Comunicado Conjunto RFB/CGIBS 24/12/2026** confirma início efetivo em **`01/03/2027`**, ADIs 8.053/8.071 homologadas pelo Min. Dias Toffoli em 21/12/2026 com eficácia imediata, referendo no plenário físico do STF pendente após destaque do Min. Flávio Dino; jan–fev/2027 destaque teste sem cobrança) e troubleshooting/cancelamento **NFS-e NT 009**.
> - **`estudante-br`:** **28 módulos PWA offline e 41 tools MCP (`0.14.0`)** — **ENEM fora do SISU** (**USP/FUVEST**, **Unicamp/COMVEST**, **Unesp/VUNESP** e guias UnB/UFPA/UERJ), **SM 2027 definitivo** (**Decreto nº 13.219/2026**), **SISU 2027** (Editais MEC/SESu nº 86/2026 de adesão IES e nº 98/2026 de seleção), **Pé-de-Meia** (Portaria MEC nº 169/2026 + calendário `.ics` 2027), checklist **ProUni** e 2ª via de boleto **FIES Caixa (SIFESWeb)**.
> - **`saude-br`:** **32 módulos PWA offline e 30 tools MCP (PyPI `0.9.2`)** — **Farmácia Popular** (Portaria GM/MS nº 12.091/2026, 41 itens gratuitos + farmácias credenciadas), **validador de receitas/controlados** (GLP-1, C3/C5, ICP-Brasil), **TFD** (Lei nº 15.390/2026), **OPM/SIGTAP**, **CONITEC/PCDTs** e **12 checklists LME**, **importação PF**, **auditoria ANS** (teto **5,11%**, **RN 563/566/623/593/561**, **Rol TUSS/DUT**, **ADI 7.265**, **operadoras CADOP/IDSS/IGR/NIP**), **Calendário PNI 2026** (`.ics`), **gestante/neonatal**, **RAPS/CAPS**, **doação de sangue/REDOME** (Portaria GM/MS nº 11.685/2026), **filas de regulação**, **prontuário LGPD/20 anos** e **Oncologia 30/60 dias** + **Lei do Acompanhante** (Lei nº 14.737/2023).
> - **`campo-br`:** **26 módulos PWA offline e 26 tools MCP (PyPI `0.7.0`, 7 prompts, 5 resources)** — **Raio-X v2**, **Energia/Irrigação** (`REN ANEEL 1.000/2021`, `Lei 15.235/2025`, `Portaria MME 137/2026`), **Delta-T 72h** (Stull 2011 + Open-Meteo centróide IBGE), **FUNRURAL 2027** (`LC 224/2025` + `LC 239/2026` prov., prazo **19/02/2027**), **Reforma LC 214/2025** (corte **R$ 3,6M**), **PF vs. PJ Rural 2027** (`LC 224/2025`, `Lei 15.270/2025`), **Renegociação Rural** (`MCR 2-6-4`, `Súmula 298 STJ`, `Res. CMN 5.315/2026`, nota `Lei 15.577/2026`), **Contratos Agrários** (Estatuto da Terra), **Romaneio de Grãos** (INs MAPA), **Pastagem/UA/ITR** (`IN SRF 256/2002`), **Boi Gordo**, **Pecuária Leiteira**, **Calagem** (IAC / 5ª Aproximação), **Semeadura**, **Calibração Hidráulica** (anti-receituário `Lei 14.785/2023`), **Medidas Agrárias Regionais**, **Plano Safra 2026/27**, **Garantia-Safra** (`40%`), **ZARC 2026/27** (3,6M linhas / 27 shards), **SISSER/PSR real** (4.063 municípios), **VTN 2026 real RFB** (3.077 municípios / 22 UFs), **PGPM/PGPAF DOU**, **IRPF/LCDPR**, **Calendário `.ics`**, **Segurado Especial**, **Trabalho Rural** e **PNAE 45%/PAA**.
> - **`atlas-risco-br`:** guia offline **Defesa Civil Alerta** (`Alerta Extremo` / `Alerta Severo` / SMS `40199`) e separação entre avisos pluviais e térmicos/não-pluviais (**Onda de Calor**).

---

## Garantias Arquiteturais Compartilhadas

- **Execução Offline-First & Local-First:** as ferramentas web rodam 100% no navegador (Vanilla JS / PWA ou MapLibre + PMTiles + DuckDB-Wasm), sem backend obrigatório, sem cookies e sem trackers. No desktop/servidor, os pacotes Python executam localmente via `uvx` ou `uv tool`.
- **Matemática Determinística & Citada:** cálculos financeiros, trabalhistas e tributários usam aritmética exata (`Decimal` em Python e `BigInt` em centavos no JS) com paridade verificada por testes automatizados em CI e citação da norma legal correspondente.
- **Privacidade Zero-PII (LGPD by design):** os modelos Pydantic v2 aplicam `extra="forbid"` e rejeitam explicitamente identificadores pessoais (`CPF`, `CNPJ`, `NIS`, `CNS`, `RG`, chaves Pix, números de matrícula ou boletim). No `mei-br`, importadores de `.ofx`/`.csv` e XML descartam PII em memória antes da auditoria; no `atlas-risco-br`, coordenadas e CEPs são cruzados localmente e consultas de clima ao vivo usam apenas o centróide IBGE do município.
- **Fontes Oficiais & Reprodutibilidade:** parâmetros normativos versionados por vigência em TOML (`MDS`, `INSS`, `MTE`, `RFB/CGSN`, `BCB`, `MEC/CAPES`, `MS/ANVISA/CNES`, `DPU`, `ANAC/ANEEL/ANATEL/ANS/ANTT`) e camadas geoespaciais com verificação SHA-256 (`IBGE`, `SGB/CPRM`, `CEMADEN`, `ANA`, `ANM`, `MIDR/S2iD`, `AdaptaBrasil`, `INMET`, `INPE`).

> **Nota informativa e de segurança:** todas as ferramentas têm caráter informativo e educacional. Os resultados não substituem análise oficial de órgãos públicos (CRAS, INSS, Receita Federal, MTE, MEC). Em situações de emergência climática ou geológica, acione imediatamente a **Defesa Civil (199)**, o **Corpo de Bombeiros (193)** ou o **SAMU (192)**.

---

## Como Conectar os Servidores MCP

Os **seis servidores cívicos** seguem o protocolo **Model Context Protocol (MCP)** em modo somente-leitura (`readOnlyHint=True`) via `stdio`, sem necessidade de chaves de API.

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
    "estudante-br": {
      "command": "uvx",
      "args": ["estudante-br", "serve"]
    },
    "saude-br": {
      "command": "uvx",
      "args": ["saude-br", "mcp"]
    },
    "campo-br": {
      "command": "uvx",
      "args": ["campo-br", "serve"]
    },
    "atlas-risco-br": {
      "command": "uvx",
      "args": ["atlas-risco-br"]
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
    "estudante-br": {
      "type": "stdio",
      "command": "uvx",
      "args": ["estudante-br", "serve"]
    },
    "saude-br": {
      "type": "stdio",
      "command": "uvx",
      "args": ["saude-br", "mcp"]
    },
    "campo-br": {
      "type": "stdio",
      "command": "uvx",
      "args": ["campo-br", "serve"]
    },
    "atlas-risco-br": {
      "type": "stdio",
      "command": "uvx",
      "args": ["atlas-risco-br"]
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
    "estudante-br": {
      "command": "uvx",
      "args": ["estudante-br", "serve"]
    },
    "saude-br": {
      "command": "uvx",
      "args": ["saude-br", "mcp"]
    },
    "campo-br": {
      "command": "uvx",
      "args": ["campo-br", "serve"]
    },
    "atlas-risco-br": {
      "command": "uvx",
      "args": ["atlas-risco-br"]
    }
  }
}
```

### Claude Code & Ajustes Operacionais

```bash
# Registro rápido no Claude Code
claude mcp add direitos-br -- uvx direitos-br serve
claude mcp add mei-br -- uvx mei-br serve
claude mcp add estudante-br -- uvx estudante-br serve
claude mcp add saude-br -- uvx saude-br mcp
claude mcp add campo-br -- uvx campo-br serve
claude mcp add atlas-risco-br -- uvx atlas-risco-br
```

- **Reduzir janela de contexto no `direitos-br`:** filtre por domínio passando `"--domains", "social,trabalho"` em `"args"` (opções: `social`, `trabalho`, `consumidor`, `saude`, `financeiro`, `tributario`, `justica`; liste com `uvx --from direitos-br direitos-br-mcp --list-domains`).
- **Modo estritamente offline no `atlas-risco-br`:** baixe os pacotes estaduais uma vez (`risco dados baixar --nacional --uf RJ`) e adicione `"env": {"ATLAS_RISCO_OFFLINE": "1"}` na configuração do servidor MCP.

---

## Outros Projetos & Contribuições Open-Source

| Projeto / Repositório | Categoria | Descrição & Acesso |
|---|---|---|
| **[`ecobr-kit`](https://github.com/vstiago/ecobr-kit)** (`v0.3.2`) | **Infraestrutura Web / PWA** | Kit compartilhado do Ecossistema Aberto BR com design tokens, runtime PWA/Service Worker, aritmética `BigInt`, proteção Zero-PII, auditoria CSP/Zero-CDN, helpers de build/paridade e workflows reutilizáveis consumidos por todos os 6 portais cívicos e pelo hub `vstiago.github.io`. |
| **[`ecobr-core`](https://github.com/vstiago/ecobr-core)** (`v0.1.3` · [PyPI](https://pypi.org/project/ecobr-core/)) | **Infraestrutura Python / MCP** | Biblioteca Python compartilhada com carregamento versionado de parâmetros TOML, políticas Zero-PII, formatação ICS RFC 5545, helpers seguros de snapshots/zip e utilitários MCP v2 do Ecossistema Aberto BR. |
| **[`vice`](https://github.com/vstiago/vice)** (`v0.9.2`) | **Ferramentas de Dev / MCP** | Compiler Explorer local-first para Vim, Neovim e VS Code com 28 adapters integrados (C/C++, CUDA PTX/SASS, AMDGPU, SPIR-V, MLIR, LLVM IR/MCA, RISC-V, WebAssembly, Swift, OCaml, Haskell, Nim, Odin, Node/V8, LuaJIT, Python bytecode/AST, SQLite VDBE, Java, Rust, Zig, Go), 326 opcodes offline em 9 ISAs e 14 subcomandos CLI em [vstiago.github.io/vice](https://vstiago.github.io/vice/). Stdlib-only Python 3.11+ com servidor MCP v3 local (`vice mcp`, 11 tools). |
| **[`cs-pokedex`](https://github.com/vstiago/cs-pokedex)** | **Arquivo Histórico / Web** | Preservação 100% estática no navegador da CaracaSoft PokéDex (Geração Advance, Delphi 2002–2009): 386 Pokémon, 355 golpes e 401 sprites em [vstiago.github.io/cs-pokedex](https://vstiago.github.io/cs-pokedex/). |
| **[`masters`](https://github.com/vstiago/masters)** | **Pesquisa Acadêmica / Arquivo** | Arquivo do mestrado no ICMC-USP (2006–2014) em [vstiago.github.io/masters](https://vstiago.github.io/masters/): algoritmo evolutivo multiobjetivo (`aemt`) em C e VHDL para estimação de frequência e fase em FPGAs, dissertação ([BDTD-USP](https://www.teses.usp.br/teses/disponiveis/55/55134/tde-14012014-105606/pt-br.php)), artigos IEEE e relatórios de IC/FAPESP. |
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

- **Civic Tech Platforms & MCP Servers:**
  - [`direitos-br`](https://github.com/vstiago/direitos-br) (`v0.25.0` · [Web App](https://vstiago.github.io/direitos-br/)) — 46 web calculators & 55+2 domain-scoped MCP tools covering Brazilian social benefits, CLT/domestic labor, INSS pensions, housing, consumer law, SUS health, banking/Pix MED, tax, and access to justice (`uvx direitos-br serve`).
  - [`mei-br`](https://github.com/vstiago/mei-br) (`v0.13.0` · [Web App](https://vstiago.github.io/mei-br/)) — 28 deterministic tools (incl. monthly `NF PF 2027` closing, product import RTS/DUIMP & export Exporta Fácil/DU-E), 28 MCP tools, 5 MCP resources, client-side `.ofx`/`.csv`/XML cash ledger & validator, and public procurement PNCP radar for Brazilian MEIs & Microenterprises (`uvx mei-br serve`).
  - [`estudante-br`](https://github.com/vstiago/estudante-br) (`v0.14.0` · [Web App](https://vstiago.github.io/estudante-br/)) — 28 offline PWA modules, 41 MCP tools, 5 MCP resources, 7 prompts, and WebMCP (`navigator.modelContext`) covering SISU Multi-ENEM, ENEM fora do SISU (USP, Unicamp, Unesp), Law 14.723/2023 quotas, FIES, ProUni, seriados, scientific Olympiads, PNAES/scholarships, undergrad (CR/IRA, ACC/extension, private IES, ABNT), grad school (CAPES/CNPq & Sucupira), technical courses (17,461 CNCT offers / IF / ETEC), ENEM essay & TRI `.ics` planner, SM-2 flashcards, EJA/ENCCEJA, attendance & Pé-de-Meia, basic education & 181,065 schools (IDEB), AEE, daycare/PNATE/PNAE, exam accessibility, school supplies, internships, apprenticeships, and CIE/DNE half-price (`uvx estudante-br serve`).
  - [`saude-br`](https://github.com/vstiago/saude-br) (`v0.9.2` · [Web App](https://vstiago.github.io/saude-br/)) — 32 offline PWA modules (5 categories), 30 read-only MCP tools, 5 MCP resources, 4 prompts, and WebMCP (strictly non-medical, Zero-PII) covering ANVISA/CMED price caps, CNES SUS units, Farmácia Popular (41 free items + accredited pharmacies), prescription/controlled-med validator, TFD, OPM/SIGTAP, CONITEC/PCDTs, personal import (PF), RENAME/CEAF (12 LME/PCDT checklists), ANS health-plan audit & operators (Rol TUSS/DUT), PNI 2026 `.ics` calendar, maternal/neonatal, RAPS/CAPS, blood/REDOME donation, regulation queues, medical records (LGPD/20y), and patient rights (Oncology 30/60d & companion laws) (`uvx saude-br mcp`).
  - [`campo-br`](https://github.com/vstiago/campo-br) (`v0.7.0` · [Web App](https://vstiago.github.io/campo-br/)) — 26 offline PWA modules, 26 read-only MCP tools, 7 prompts, 5 MCP resources, and WebMCP covering Raio-X v2, ZARC 2026/27 (5,573 IBGE municipalities), FUNRURAL 2027, Rural Tax Reform (LC 214/2025), Plano Safra/PROAGRO/Garantia-Safra, ITR/VTN 2026, IRPF/LCDPR, rural `.ics` calendar, Segurado Especial, rural labor, PNAE 45%/PAA, PGPM/PGPAF, agrarian contracts, PF vs. PJ Rural, credit renegotiation, grain grading, pasture/cattle/dairy, liming/seeding/sprayer calibration/regional units, rural electricity/irrigation, and 72h Delta-T spray windows (`uvx campo-br serve`).
  - [`atlas-risco-br`](https://github.com/vstiago/atlas-risco-br) (`v0.2.1` · [Web Map](https://vstiago.github.io/atlas-risco-br/)) — Local-first climate & disaster risk engine across all 5,573 Brazilian municipalities (`GeoParquet 1.1` / `DuckDB` / `PMTiles` / `DuckDB-Wasm` + CEMADEN/INMET alerts, `uvx atlas-risco-br`).
- **Dev Tooling:**
  - [`ecobr-kit`](https://github.com/vstiago/ecobr-kit) (`v0.3.2`) — Shared design system, offline web primitives, canonical ecosystem registry, CSP/Zero-CDN/SW-bypass audit, build/parity helpers, and reusable GitHub Actions workflows used across all portals.
  - [`ecobr-core`](https://github.com/vstiago/ecobr-core) (`v0.1.3` · [PyPI](https://pypi.org/project/ecobr-core/)) — Shared Python runtime library for versioned TOML parameter loading, Zero-PII policies, RFC 5545 ICS helpers, safe snapshot/zip verification, and MCP v2 utilities.
  - [`vice`](https://github.com/vstiago/vice) (`v0.9.2` · [Homepage](https://vstiago.github.io/vice/)) — Local-first, stdlib-only Compiler Explorer for Vim, Neovim, and VS Code with 28 built-in adapters (C/C++, CUDA PTX/SASS, AMDGPU, SPIR-V, MLIR, LLVM IR/MCA, RISC-V, WebAssembly, Swift, OCaml, Haskell, Nim, Odin, Node/V8, LuaJIT, Python, SQLite, Java, Rust, Zig, Go), 326 offline opcodes across 9 ISAs, 14 CLI subcommands, and an MCP v3 stdio server (`vice mcp`, 11 tools).
- **2026→2027 Transition Highlights (minimum wage finalized at `R$ 1,743.00` by Decree `13.219/2026`; other 2027 items such as INSS/CBS/LOA remain provisional where pending decree/ruling):** 2027 Abono Salarial income ceiling (`R$ 2,874.00`; max benefit 1 SM) and 2027 `.ics` calendars; `mei-br` v0.13.0 (28 tools incl. monthly `NF PF 2027` closing, product import RTS/DUIMP & export Exporta Fácil/DU-E), CGSN Res. 196/2026 (amending Res. 140/2018), Senate Res. 61/2026 (10.5% ref. / 10.4% effective CBS + 0.1% test IBS; effective collection confirmed for `01/03/2027` via Comunicado Conjunto RFB/CGIBS 24/12/2026 and ADIs 8.053/8.071, STF plenary referendum pending, Jan–Feb 2027 test-display only) and NFS-e NT 009 troubleshooting; `estudante-br` v0.14.0 (28 offline PWA modules, 41 MCP tools, ENEM fora do SISU for USP/Unicamp/Unesp, SISU 2027 Editais 86/2026 & 98/2026, Pé-de-Meia Portaria MEC 169/2026, and FIES Caixa SIFESWeb guidance); `saude-br` v0.9.2 (32 offline PWA modules, 30 MCP tools, prescriptions/controlled meds, TFD, OPM/SIGTAP, CONITEC/PCDTs, personal import, ANS operators, maternal/neonatal, RAPS, blood/REDOME, regulation queues, and medical records); `campo-br` v0.7.0 (26 offline PWA modules, 26 MCP tools, ZARC 2026/27, FUNRURAL 2027, LC 214/2025, SISSER/PSR, VTN 2026 RFB, and 72h Delta-T); plus offline Defesa Civil Alerta (`40199`) and pluvial vs. heatwave separation in `atlas-risco-br`.
- **Discovery & AI Indexing:** Citizen Portal at [vstiago.github.io](https://vstiago.github.io/) · Developer & MCP Hub at [vstiago.github.io/dev](https://vstiago.github.io/dev/) · Machine-readable index at [vstiago.github.io/llms.txt](https://vstiago.github.io/llms.txt).
