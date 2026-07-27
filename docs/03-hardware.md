# Hardware

## Blocos previstos

| ID | Bloco | Estado |
|---|---|---|
| HW-13-01 | STM32H7/ESP32-P4 | a selecionar/projetar |
| HW-13-02 | ADS131M08 | a selecionar/projetar |
| HW-13-03 | front-end por canal | a selecionar/projetar |
| HW-13-04 | TCs/TPs externos | a selecionar/projetar |
| HW-13-05 | GPS/NTP | a selecionar/projetar |
| HW-13-06 | armazenamento de massa | a selecionar/projetar |

## Entregáveis obrigatórios

- esquemático editável com revisão e notas de projeto;
- PCB com regras de classe, stack-up, DRC e revisão visual;
- bibliotecas locais para símbolos/footprints não padronizados;
- BOM com fabricante, MPN, quantidade, substitutos e estado de estoque;
- arquivos de fabricação gerados de commit identificado;
- desenho de montagem, chicotes, pinagem e pontos de teste;
- orçamento de potência e árvore de alimentação;
- análise de falhas de boot/reset e proteções;
- modelo 3D mecânico e verificação de envelopes quando houver gabinete.

## Regras de desenvolvimento

1. Selecionar componentes por requisitos elétricos, ambientais e de ciclo de
   vida, não apenas por disponibilidade imediata.
2. Registrar cálculos de dissipação, margens de tensão/corrente e tolerâncias.
3. Separar domínio sensível, potência e comunicação no esquema e layout.
4. Qualquer exceção de roteamento deve ser local, justificada e auditável.
5. Revisar footprint contra desenho do fabricante e, no protótipo, contra a peça
   física antes do pedido.

## Estado atual

Não há fonte eletrônica criada nesta baseline. A lista acima é arquitetura
pretendida e deverá ser transformada em requisitos elétricos antes do KiCad.
