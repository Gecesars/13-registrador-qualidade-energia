# Requisitos

## Objetivo do sistema

Registrar eventos e indicadores trifásicos com oscilografia, sincronismo e memorial de cálculo reproduzível para análise técnica de qualidade de energia.

## Requisitos funcionais iniciais

| ID | Requisito | Verificação prevista |
|---|---|---|
| F-13-01 | ADCs simultâneos | teste, inspeção ou demonstração documentada |
| F-13-02 | grandezas elétricas | teste, inspeção ou demonstração documentada |
| F-13-03 | eventos | teste, inspeção ou demonstração documentada |
| F-13-04 | oscilografia | teste, inspeção ou demonstração documentada |
| F-13-05 | sincronismo | teste, inspeção ou demonstração documentada |
| F-13-06 | relatório reproduzível | teste, inspeção ou demonstração documentada |

## Requisitos de aceite do MVP

| ID | Critério | Evidência requerida |
|---|---|---|
| A-13-01 | amplitude/fase/temperatura caracterizadas | evidência anexada ao relatório de validação |
| A-13-02 | canais sem lacuna oculta | evidência anexada ao relatório de validação |
| A-13-03 | eventos sintéticos detectados | evidência anexada ao relatório de validação |
| A-13-04 | sincronismo registrado | evidência anexada ao relatório de validação |
| A-13-05 | relatório recalculável | evidência anexada ao relatório de validação |

## Requisitos não funcionais comuns

- estado de falha deve ser explícito e registrável;
- configurações e formatos de dados devem possuir versão;
- atualização não pode apagar calibração ou identidade sem confirmação;
- logs precisam distinguir tempo de aquisição e de recepção quando aplicável;
- montagem, teste e recuperação devem ser reproduzíveis por outra pessoa;
- nenhuma meta de desempenho será convertida em alegação comercial sem ensaio.

## Dentro do escopo

- ADCs simultâneos
- grandezas elétricas
- eventos
- oscilografia
- sincronismo
- relatório reproduzível

## Fora do escopo da primeira versão

- classe A/S declarada sem ensaio
- validade legal automática
- instalação por pessoa não habilitada

## Dependências

- normas vigentes
- fonte/calibrador
- analisador de referência
- profissional de segurança elétrica

Mudanças de requisito serão registradas no changelog e, quando alterarem uma
decisão estrutural, em `project-management/DECISIONS.md`.
