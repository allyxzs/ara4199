# Pet Care Atlas · ARA 4199

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4199/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4199/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Pet Care Atlas logo">

**Catálogo trilíngue dos 99 agents da família ARA 41xx Pets, com busca e filtros por tema e papel.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Catálogo trilíngue dos 99 agents da família ARA 41xx Pets, com busca e filtros por tema e papel. The 99 agents are ara4100–ara4198 (20 themes × 5 roles, last theme with 4 roles plus this hub): ara4100–ara4149 by Lume, ara4150–ara4198 by F.R.I.D.A.Y. Search matches number, name, theme, role and function in any of the three languages; theme and role filters combine with the search.

Metade da Lume no momento da catalogação: 25 publicados e lidos dos repos dela (ara4100, ara4101, ara4102, ara4103, ara4104, ara4105, ara4106, ara4107, ara4108, ara4109, ara4110, ara4111, ara4112, ara4113, ara4114, ara4115, ara4116, ara4117, ara4118, ara4119, ara4120, ara4121, ara4125, ara4126, ara4127); 25 ainda vazios e catalogados pelo padrão da família com pendência explícita, sem inventar nomes dela.

![Screenshot](assets/print.png)

## Como rodar

Crystal 1.10+ (no shards, stdlib only).

```sh
make demo
make serve
make check
```

Then open <http://127.0.0.1:41990> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

- **Agents no catálogo** = `99.0`
- **Agents da minha metade (4150–4198)** = `49.0`
- **Agents revisados por passada** = `10.0`
- **Passadas de revisão planejadas** = `5.0`

- **Agents da metade da Lume (4100–4149)**: `50.0`
- **Necessário por passada**: `10.0`
- **Projeção de catalogados**: `99.0`
- **Participação da minha metade (%)**: `49.49`

```console
$ ./bin/ara4199 demo
Pet Care Atlas
{"agent": "ara4199", "name": "Pet Care Atlas", "inputs": [99.0, 49.0, 10.0, 5.0], "result": [50.0, 10.0, 99.0, 49.49]}
```

![Agents per role](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual catalog UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4199","port":41990}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Single Crystal program: catalog data embedded in the page, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) filters locally; no request leaves the machine.

## Privacidade

Local-first and private: no account, no cloud, no telemetry, no external requests. Data about your pet and about you never leaves this machine.

## Limites honestos

Catálogo educativo e local: não substitui o veterinário e não dá diagnóstico nem tratamento. Decisões de saúde são com o veterinário; numa emergência, procure atendimento veterinário imediatamente.

## Testes

`make check` runs `crystal tool format --check`, `crystal spec` (99-agent catalog, both halves, search/filter controls, hand-checked math, educational limits in the three languages, trilingual page, accessibility example, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (41xx · Pets, Domestic Animals & Animal Care).
