# Arquitetura do sistema

## Contexto

Registrar eventos e indicadores trifásicos com oscilografia, sincronismo e memorial de cálculo reproduzível para análise técnica de qualidade de energia.

## Fluxo funcional

```text
fontes/sensores → proteção e aquisição → processamento local
        → armazenamento/buffer → comunicação → aplicação/operador
        ← configuração autorizada, versionada e auditável
```

O sentido de retorno representa configuração; comandos que possam produzir
efeito físico só serão habilitados quando estiverem explicitamente no escopo e
possuírem intertravamentos.

## Blocos de hardware

- STM32H7/ESP32-P4
- ADS131M08
- front-end por canal
- TCs/TPs externos
- GPS/NTP
- armazenamento de massa

## Blocos de software

- DSP/FFT
- agregações
- detecção de eventos
- buffer pré/pós-evento
- sincronismo
- gerador de relatório

## Interfaces de fronteira

- tensão/corrente condicionadas
- GPS/NTP
- Ethernet/USB
- arquivos de oscilografia/PDF

## Princípios

- aquisição e função segura continuam operando sem backend;
- transporte não altera unidade, qualidade ou significado do dado;
- drivers, domínio e apresentação permanecem desacoplados;
- hardware específico fica atrás de uma HAL ou adaptador testável;
- estados de boot, reset, brownout, sensor inválido e link ausente são definidos;
- relógio, identidade, configuração e calibração têm origem conhecida.

## Distribuição prevista

- fonte de distúrbios
- comparação com analisador de referência
- calibração
- piloto industrial

Diagramas elétricos, de implantação, sequência e estados serão adicionados às
fontes editáveis antes do gate de protótipo.
