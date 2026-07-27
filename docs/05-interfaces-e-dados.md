# Interfaces e modelo de dados

## Interfaces

| ID | Interface | Contrato a documentar |
|---|---|---|
| IF-13-01 | tensão/corrente condicionadas | direção, níveis, conector/protocolo e falhas a definir |
| IF-13-02 | GPS/NTP | direção, níveis, conector/protocolo e falhas a definir |
| IF-13-03 | Ethernet/USB | direção, níveis, conector/protocolo e falhas a definir |
| IF-13-04 | arquivos de oscilografia/PDF | direção, níveis, conector/protocolo e falhas a definir |

Para cada interface elétrica serão registrados pinos, níveis absolutos,
referência de terra, isolação, proteção, direção, estado em reset e chicote. Para
cada protocolo serão registrados framing, versão, autenticação, timeout,
repetição, idempotência e compatibilidade.

## Entidades e grandezas

| ID | Dado | Metadados obrigatórios |
|---|---|---|
| D-13-01 | amostras e calibração | unidade, faixa, qualidade e retenção a definir |
| D-13-02 | agregações | unidade, faixa, qualidade e retenção a definir |
| D-13-03 | evento e oscilografia | unidade, faixa, qualidade e retenção a definir |
| D-13-04 | estado do relógio | unidade, faixa, qualidade e retenção a definir |
| D-13-05 | versão de algoritmo | unidade, faixa, qualidade e retenção a definir |

## Regras de dados

- valor inválido não é zero;
- unidade e escala pertencem ao contrato;
- dado atrasado ou reconstruído deve ser identificável;
- identidade de dispositivo e calibração não podem ser inferidas pelo endereço;
- alterações de schema exigem migração e teste de compatibilidade;
- retenção e acesso devem respeitar a finalidade declarada.
