# Software e firmware

## Componentes previstos

| ID | Componente | Estado |
|---|---|---|
| SW-13-01 | DSP/FFT | planejado |
| SW-13-02 | agregações | planejado |
| SW-13-03 | detecção de eventos | planejado |
| SW-13-04 | buffer pré/pós-evento | planejado |
| SW-13-05 | sincronismo | planejado |
| SW-13-06 | gerador de relatório | planejado |

## Organização proposta

- `firmware/`: HAL, drivers, serviços de domínio e testes embarcados;
- `software/backend/`: ingestão, regras, persistência e APIs;
- `software/frontend/`: interface de usuário;
- `software/tools/`: calibração, provisionamento, exportação e diagnóstico;
- configurações e protocolos terão schema e número de versão.

## Requisitos de qualidade

- build reproduzível e dependências fixadas;
- análise estática, formatação e testes executáveis em CI;
- testes unitários do domínio sem exigir hardware;
- simuladores/fakes para sensores e protocolos;
- watchdog, métricas de saúde e logs sem segredos;
- atualização com verificação, migração de configuração e recuperação;
- limites de fila, timeout, repetição e descarte explicitamente definidos.

## Dados fundamentais

- amostras e calibração
- agregações
- evento e oscilografia
- estado do relógio
- versão de algoritmo

## Estado atual

Não há implementação nesta baseline. O primeiro commit de código deverá incluir
instruções de build/teste e um teste mínimo automatizado.
