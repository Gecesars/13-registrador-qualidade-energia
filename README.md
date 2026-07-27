# Projeto 13 — Registrador de Qualidade de Energia

**Categoria:** Energia/metrologia
**Estado:** concepção documentada; implementação ainda não iniciada
**Baseline documental:** 2026-07-26

## Objetivo

Registrar eventos e indicadores trifásicos com oscilografia, sincronismo e memorial de cálculo reproduzível para análise técnica de qualidade de energia.

## Usuários

- indústrias
- consultores elétricos
- hospitais
- gestores de energia

## MVP

Bancada trifásica para tensão, frequência, interrupções, sags/swells e harmônicos, com oscilografia e relatório técnico sem alegar classe metrológica.

## Estrutura

- `docs/`: especificação técnica e operacional.
- `project-management/`: andamento, backlog, riscos, decisões e atas.
- `hardware/`: fontes eletrônicas e BOM quando o desenvolvimento começar.
- `firmware/`: software embarcado e testes.
- `software/`: backend, frontend, aplicativos e ferramentas.
- `mechanical/`: gabinetes, suportes e desenhos.
- `simulation/`: modelos e estudos.
- `tests/`: planos, fixtures, dados e evidências.
- `manufacturing/`: fabricação, montagem e implantação.
- `tools/`: automação reproduzível.

## Regras de estado

Uma caixa marcada representa evidência existente, não intenção. O projeto não
deve ser apresentado como protótipo, validado ou comercial até que os gates
correspondentes em `project-management/ROADMAP.md` estejam concluídos.

Comece por [`docs/README.md`](docs/README.md) e
[`project-management/STATUS.md`](project-management/STATUS.md).
