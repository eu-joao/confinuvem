# Precificação do suporte pós-migração

> Estimativa inicial para discussão da equipe. Os valores não representam uma tabela comercial aprovada nem estabelecem níveis de serviço ainda não definidos.

## 1. Escopo considerado

A assinatura reúne:

- Acesso à plataforma ConfiNuvem, com dashboards e estado atual dos indicadores.
- Acompanhamento automatizado de backups, disponibilidade, armazenamento, alertas de segurança e histórico de ocorrências.
- Triagem e diagnóstico automatizados, com correções reversíveis de baixo risco somente quando previamente autorizadas.
- Análise humana das ocorrências críticas e contato proativo com o cliente quando necessário.

A assinatura não inclui novas migrações, projetos de implantação, consultoria pontual, desenvolvimento de integrações sob medida ou atendimento 24/7. Esses serviços devem ser orçados separadamente. Horários, prazos de resposta, frequência contratual das verificações e SLAs continuam pendentes de definição.

## 2. Metodologias consideradas

| Modelo | Vantagem | Limitação para a ConfiNuvem |
|---|---|---|
| Preço fixo único | Fácil de explicar e administrar | Não diferencia ambientes com volumes e esforços muito distintos |
| Por usuário ou dispositivo | Escala com o tamanho da organização | O serviço acompanha ambientes, backups e indicadores, não o suporte individual a cada usuário ou dispositivo |
| Por consumo | Acompanha custos variáveis, como armazenamento | Pode gerar mensalidades imprevisíveis e dificultar a compreensão do cliente |
| Por faixas (tiered) | Oferece opções simples para perfis diferentes | Exige limites claros e revisão para evitar que um plano absorva clientes muito diferentes |
| Híbrido: faixa + consumo excedente | Combina mensalidade previsível com repasse de custos relevantes | Requer medição básica do consumo e regras transparentes para excedentes |

**Metodologia proposta:** modelo híbrido com três faixas simples. Cada faixa possui mensalidade que cobre o acompanhamento padrão e uma capacidade de referência. Consumos ou necessidades fora da faixa são avaliados e orçados separadamente. Isso preserva a previsibilidade para PMEs sem transferir à ConfiNuvem custos variáveis ilimitados.

A precificação por valor percebido pode orientar revisões futuras, mas ainda não há histórico de clientes, resultados mensuráveis ou pesquisa de disposição a pagar suficiente para utilizá-la como base principal.

## 3. Premissas financeiras

### 3.1 Custos tecnológicos

A estimativa financeira inicial considera quatro clientes e total de R$ 225,24/mês:

- Infraestrutura compartilhada (Lightsail + configuração-base do Secrets Manager): R$ 155,20/mês, ou R$ 38,80 por cliente com quatro clientes ativos.
- S3: R$ 70,04/mês para 312 GB, equivalente a R$ 17,51 por cliente na hipótese de consumo igual.
- O componente S3 é atribuído por cliente conforme o armazenamento efetivo; R$ 17,51 é apenas a referência para 50 GB de dados originais por cliente.

Para os cenários abaixo, o armazenamento estimado mantém as premissas de 1% de alteração diária, retenção de 30 dias e margem técnica de 20%:

`(volume original + volume original × 1% × 30) × 1,20`

| Faixa | Dados originais de referência | Armazenamento estimado | S3 mensal estimado |
|---|---:|---:|---:|
| Essencial | 50 GB | 78 GB | R$ 17,51 |
| Padrão | 100 GB | 156 GB | R$ 35,02 |
| Ampliado | 200 GB | 312 GB | R$ 70,04 |

O custo compartilhado de R$ 38,80 pressupõe quatro clientes ativos usando a mesma VPS e a configuração-base do Secrets Manager. Se a quantidade de clientes mudar, o rateio deve ser recalculado. Chamadas do Secrets Manager, operações do S3, recuperação, transferência excedente e impostos ainda não estão incluídos.

### 3.2 Trabalho humano

O plano de marketing estima custo fixo de R$ 8.307,24/mês e capacidade produtiva de 336 horas/mês, resultando em custo fixo de R$ 24,72 por hora.

Para simular o esforço de acompanhamento, foram adotadas hipóteses internas de horas mensais por cliente:

- Essencial: 1 hora.
- Padrão: 2 horas.
- Ampliado: 4 horas.

Essas horas são premissas de planejamento para triagem, revisão de alertas críticos, contato e administração do acompanhamento. Não são franquias de atendimento garantidas nem SLAs. O esforço real deve ser medido durante a operação e ajustado conforme a quantidade e a complexidade das ocorrências.

O custo variável de R$ 12,00/hora do plano de marketing foi calculado para projetos de migração e não foi aplicado à assinatura, pois não representa um custo identificado do acompanhamento recorrente.

## 4. Cálculo de referência

A taxa de markup do plano de marketing é 1,4286, derivada de 30% para impostos, meios de pagamento, lucro e investimentos. Ela é reaproveitada apenas como hipótese inicial, sujeita à validação contábil e tributária para receitas recorrentes.

Fórmula:

`Preço de referência = (custo compartilhado + custo variável de infraestrutura + horas humanas × R$ 24,72) × 1,4286`

| Componente mensal | Essencial | Padrão | Ampliado |
|---|---:|---:|---:|
| Infraestrutura compartilhada | R$ 38,80 | R$ 38,80 | R$ 38,80 |
| S3 estimado | R$ 17,51 | R$ 35,02 | R$ 70,04 |
| Trabalho humano estimado | R$ 24,72 | R$ 49,44 | R$ 98,88 |
| **Custo estimado** | **R$ 81,03** | **R$ 123,26** | **R$ 207,72** |
| Preço calculado antes do arredondamento | R$ 115,76 | R$ 176,09 | R$ 296,74 |
| **Preço mensal sugerido** | **R$ 119,00** | **R$ 179,00** | **R$ 299,00** |

Os preços sugeridos foram arredondados para valores comerciais simples. São referências para discussão, não preços aprovados. A estimativa não inclui os custos variáveis ainda pendentes na issue #8 nem validação da equipe sobre a divisão de custos compartilhados na issue #9.

## 5. Faixas comerciais ilustrativas

| Plano | Capacidade de referência | Acompanhamento humano estimado |
|---|---|---:|
| Essencial — R$ 119/mês | 1 ambiente; até 50 GB de dados originais para backup | 1 h/mês de esforço estimado |
| Padrão — R$ 179/mês | 1 ambiente; até 100 GB de dados originais para backup | 2 h/mês de esforço estimado |
| Ampliado — R$ 299/mês | Até 2 ambientes; até 200 GB de dados originais para backup no total | 4 h/mês de esforço estimado |

Todos os planos incluem acesso aos dashboards e aos indicadores definidos no escopo funcional. As faixas diferenciam capacidade acompanhada e esforço de análise, não prometem disponibilidade ou resposta em horários específicos. O que exceder os limites deve ser revisto com o cliente e pode exigir ajuste de plano ou orçamento adicional. Não se deve executar cobrança automática de excedentes sem regra contratual previamente aprovada.

## 6. Cobrança mensal e anual

| Plano | Mensal | Anual sem desconto | Anual com desconto ilustrativo de 5% | Equivalente mensal com 5% |
|---|---:|---:|---:|---:|
| Essencial | R$ 119,00 | R$ 1.428,00 | R$ 1.356,60 | R$ 113,05 |
| Padrão | R$ 179,00 | R$ 2.148,00 | R$ 2.040,60 | R$ 170,05 |
| Ampliado | R$ 299,00 | R$ 3.588,00 | R$ 3.408,60 | R$ 284,05 |

- **Mensal:** menor compromisso inicial e maior flexibilidade para pequenas empresas; receita menos previsível.
- **Anual:** maior previsibilidade e possibilidade de pagamento antecipado; exige confiança do cliente e pode representar um desembolso inicial mais alto.
- **Desconto anual de 5%:** hipótese comercial para avaliação, não decisão. Só deve ser adotado depois de verificar o efeito sobre margem, taxas de pagamento, inadimplência e regras de cancelamento.

A recomendação inicial é oferecer as duas periodicidades, mantendo o preço mensal como referência e tratando eventual desconto anual como incentivo condicionado à validação financeira.

## 7. Comparação com referências de mercado

As referências públicas encontradas não são diretamente equivalentes ao serviço da ConfiNuvem:

- A [Cyvra — guia de suporte de TI gerenciado para PMEs](https://www.cyvra.com.br/guides/managed-it-support-guide), atualizado em novembro de 2026, apresenta faixas ilustrativas de R$ 80 a R$ 600 por usuário/mês, variando conforme cobertura e escopo. O próprio guia ressalta que são estimativas, não resultado de pesquisa de mercado.
- A [Databit — serviço MSP](https://databit.com.br/servicos-ti/msp) publica valores por dispositivo e servidor, além de contrato mínimo mensal. O escopo inclui gestão mais ampla de TI, portanto não deve ser comparado diretamente com o acompanhamento pós-migração.

Esses exemplos servem apenas como contexto de posicionamento. Não justificam, isoladamente, os preços propostos. A validação mais relevante deverá vir de conversas com potenciais clientes e da medição do custo real de atendimento.

## 8. Revisão e validação

Revisar os valores após os primeiros contratos ou quando houver mudança relevante de infraestrutura, volume de dados, frequência de ocorrências ou esforço humano. A revisão deve considerar:

1. Número de clientes ativos e capacidade disponível na VPS.
2. Armazenamento, operações, recuperação e transferência por cliente.
3. Horas reais de análise, atendimento e administração por faixa.
4. Custos tributários e taxas efetivas de cobrança recorrente.
5. Aceitação dos preços por pequenas empresas e comércios.
6. Sobreposição entre os R$ 150,00 de licenças no plano de marketing e os custos tecnológicos já contabilizados.

A assinatura deve permanecer separada dos valores de avaliação, planejamento, execução de migração, capacitação contratada como projeto e consultorias pontuais.

## 9. Referências internas

- [Acompanhamento pós-migração](acompanhamento-pos-migracao.md) — escopo funcional e limites de autonomia.
- [Estimativa financeira inicial](estimativa-financeira-inicial.md) — arquitetura e custos tecnológicos.
- [Plano de marketing](plano-de-marketing.md) — custos fixos, capacidade produtiva e markup.
- Issues [#8](https://github.com/eu-joao/confinuvem/issues/8) e [#9](https://github.com/eu-joao/confinuvem/issues/9) — validação de custos e rateio.
