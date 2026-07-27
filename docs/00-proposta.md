### Projeto 13 — Registrador de Qualidade de Energia (PRODIST/ANEEL)

**Descrição:** Registrador de sags, swells, THD e interrupções com relatório automático no formato aceito para contestação junto à distribuidora — o relatório vira ressarcimento para o cliente.

**Funcionamento detalhado:** canais simultâneos amostram tensão e corrente,
mantêm relógio qualificado e executam cálculos por janelas definidos em um
memorial de algoritmos. Eventos preservam valores agregados e oscilografia antes
e depois do disparo. O relatório referencia configuração, período, lacunas,
qualidade do sincronismo e versão do algoritmo para que o resultado possa ser
reproduzido e auditado.

**MVP verificável:** registrador trifásico de bancada para tensão, frequência,
interrupções, afundamentos/elevações e harmônicos, com oscilografia e relatório
técnico. Alegações de classe metrológica ou aceitação regulatória somente serão
feitas após comparação formal e calibração apropriada.

**Critérios de aceite principais:**
- cadeia analógica caracterizada em amplitude, fase, temperatura e frequência;
- todos os canais amostrados simultaneamente, sem lacunas ocultas;
- eventos sintéticos detectados nos limiares e durações especificados;
- relógio, perda de sincronismo e incerteza registrados no arquivo;
- relatório recalculável a partir dos dados e da versão de software arquivados.

**Dependências e riscos:** normas e procedimentos regulatórios mudam, TCs/TPs
dominam parte da incerteza, ensaios exigem fonte de referência e o produto não
deve prometer validade legal automática antes da qualificação correspondente.

**Especificação técnica:**
- Amostragem trifásica ≥ 15,36 kHz/canal (256 amostras/ciclo); classe S da IEC 61000-4-30 como referência de projeto
- Grandezas do PRODIST Módulo 8: DRP/DRC, THD, desequilíbrio, flutuação (flicker), interrupções
- Memória de massa para oscilografia de eventos; sincronismo por GPS/NTP
- Relatório automático em PDF conforme métricas regulatórias

**Hardware:** STM32H7 ou ESP32-P4 + ADCs simultâneos (ADS131M08); TCs/TPs externos; grau de proteção para painel.

**Etapas de desenvolvimento:**
1. Estudo do PRODIST Módulo 8 e definição formal dos cálculos (documento de algoritmos)
2. Front-end analógico e validação com fonte de distúrbios (ou gerador arbitrário + amplificador)
3. Firmware DSP: FFT janelada, agregações de 10 min, detecção de eventos
4. Gerador de relatório e portal de laudos
5. Comparação lado a lado com analisador comercial classe A para validar exatidão
6. Piloto em indústria com problema real de qualidade de energia

**Documentação a produzir:** memorial de cálculo dos indicadores, procedimento de instalação por eletricista, modelo de laudo, guia de contestação junto à distribuidora.

**Mercado:** indústrias, supermercados, hospitais; venda + laudo recorrente.

---
