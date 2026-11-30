# Estimativa financeira inicial

> Estimativa de infraestrutura e fluxo de caixa para iniciar a operação da ConfiNuvem. Os valores são referências de planejamento, não cotações vinculantes.

## 1. Estrutura considerada

A proposta combina uma infraestrutura central pequena com componentes instalados nos ambientes dos clientes:

| Componente | Onde funciona | Solução |
|---|---|---|
| Repositórios e DevOps | Equipe ConfiNuvem | GitHub Free |
| CI/CD e infraestrutura como código | GitHub Actions | Runners hospedados pelo GitHub, OpenTofu e Ansible Core |
| Monitoramento e dashboards | Uma VPS central | Prometheus e Grafana |
| Coleta de métricas e telemetria | Cada ambiente de cliente | OpenTelemetry Collector, enviando dados à infraestrutura central |
| Backup | Cada ambiente de cliente | Restic, enviando backups criptografados para o AWS S3 |
| Gerenciamento de segredos | Serviço gerenciado AWS | AWS Secrets Manager |

Assim, não é necessário manter uma estrutura completa de monitoramento em cada cliente. Os coletores ficam nos ambientes individuais e enviam os dados para a VPS central, onde Prometheus armazena as métricas e Grafana apresenta os dashboards. A VPS atende inicialmente os quatro clientes.

O Restic executa os backups em cada ambiente, mas o armazenamento fica na AWS. Cada cliente deve ter repositório e credenciais separados, evitando compartilhamento de acesso aos dados.

## 2. Premissas de cálculo

| Premissa | Valor adotado |
|---|---:|
| Integrantes | 4 |
| Clientes atendidos na estimativa de infraestrutura | 4 |
| Ambientes monitorados | 1 por cliente |
| Dados originais para backup | 50 GB por cliente |
| Alteração diária estimada | 1% do volume original |
| Retenção | 30 dias |
| Margem técnica para armazenamento | 20% |
| Região AWS | São Paulo (sa-east-1) |
| Câmbio de referência | US$ 1 = R$ 5,5430 |

Os 50 GB por cliente são uma hipótese simples para o planejamento inicial, não uma média de mercado. O consumo real deverá ser ajustado conforme os primeiros ambientes atendidos.

O repositório estimado por cliente considera o volume original, 30 dias de alterações e uma margem de 20%:

`(50 GB + 50 GB × 1% × 30) × 1,20 = 78 GB`

Para quatro clientes, a estimativa é de 312 GB armazenados no S3.

## 3. Custos mensais estimados de infraestrutura

| Item | Referência | Custo mensal |
|---|---|---:|
| GitHub Free | 4 integrantes | R$ 0,00 |
| VPS AWS Lightsail | Linux, 4 GB RAM, 2 vCPU, 80 GB SSD e 4 TB de transferência | R$ 133,03 |
| AWS S3 Standard | 312 GB × US$ 0,0405/GB-mês | R$ 70,04 |
| AWS Secrets Manager | 10 segredos × US$ 0,40/mês | R$ 22,17 |
| Prometheus, Grafana, OpenTelemetry, Restic, OpenTofu e Ansible Core | Software sem custo de licença | R$ 0,00 |
| **Total estimado** | | **R$ 225,24/mês** |

**Custo anual estimado: R$ 2.702,88.**

A VPS de 4 GB é uma referência inicial para uma operação pequena com quatro clientes e retenção moderada. O consumo de CPU, memória, disco e telemetria deve ser acompanhado para verificar se ela comporta a carga real. O valor não inclui crescimento de infraestrutura.

## 4. O que não está incluído na estimativa de infraestrutura

- Requisições, recuperação, restauração, transferência excedente e impostos da AWS.
- Aumento do volume de backups ou da retenção.
- Hospedagem, banco de dados e domínio da plataforma própria ConfiNuvem, caso não sejam atendidos pela VPS estimada.
- Horas de implantação, análise humana, suporte e administração.
- Custos fixos gerais já registrados no plano de marketing.

O plano de marketing registra custo fixo total de R$ 8.307,24/mês. Esse valor não foi somado novamente nesta seção. Na projeção de fluxo de caixa, os custos fixos e a infraestrutura são somados separadamente, assumindo que não há sobreposição. A equipe deve confirmar se os R$ 150,00 previstos para licenças de software já contemplam algum item desta estimativa, evitando duplicidade.

## 5. Fontes de preços

Valores consultados em 29/11/2026, salvo indicação diferente:

- [GitHub — planos e preços](https://github.com/pricing)
- [AWS Lightsail — preços](https://aws.amazon.com/lightsail/pricing/)
- [AWS S3 — preços](https://aws.amazon.com/s3/pricing/)
- [AWS Secrets Manager — preços](https://aws.amazon.com/secrets-manager/pricing/)
- [Prometheus — documentação](https://prometheus.io/docs/introduction/overview/)
- [Grafana — documentação](https://grafana.com/docs/grafana/latest/)
- [OpenTelemetry — documentação](https://opentelemetry.io/docs/)
- [Restic — documentação](https://restic.readthedocs.io/)
- [Banco Central — histórico de cotações PTAX](https://www.bcb.gov.br/estabilidadefinanceira/historicocotacoes)

O preço do S3 Standard em São Paulo foi estimado em US$ 0,0405/GB-mês, conforme consulta à tabela regional da AWS em 12/10/2026. O câmbio usa a PTAX de venda de 27/11/2026. Os valores devem ser atualizados antes de uma contratação.

## 6. Projeção simplificada de fluxo de caixa — 12 meses

A projeção adapta a orientação do modelo do professor à atividade da ConfiNuvem. Em vez de considerar 200 horas mensais de desenvolvimento de software, utiliza projetos de migração e a receita recorrente do suporte pós-migração.

### 6.1 Premissas da projeção

- **Saldo inicial:** R$ 0,00.
- **Clientes acumulados:** 1, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20 e 25, seguindo a progressão do modelo do professor.
- **Projetos novos:** a diferença entre o total de clientes de cada mês e o total do mês anterior.
- **Projeto de migração:** referência de 40 horas a R$ 52,46 por hora, totalizando R$ 2.098,40 por projeto.
- **Custo variável:** R$ 480,00 por projeto, conforme a estimativa do plano de marketing.
- **Suporte pós-migração:** R$ 120,00 por cliente ativo ao mês, conforme o valor de referência incorporado ao plano de marketing. A projeção considera que todos os clientes contratam esse serviço a partir do mês da migração e permanecem na base nos meses seguintes. A adesão integral é uma hipótese do cenário, não uma garantia de contratação.
- **Custos fixos:** R$ 8.307,24 por mês, conforme o plano de marketing. Incluem pró-labore dos quatro sócios e INSS sobre o pró-labore.
- **Infraestrutura:** R$ 225,24 por mês, conforme a estimativa desta documentação.
- **Tributos:** estimativa simplificada de 6% sobre a receita total. É uma hipótese de planejamento baseada no percentual usado no markup do plano de marketing, não um cálculo tributário oficial.
- **Taxa de cartão:** não incluída, pois não se presume que todas as vendas serão recebidas por cartão.
- **Investimento inicial, inadimplência e variação de datas de recebimento/pagamento:** não considerados.

### 6.2 Entradas, saídas e saldo de caixa

A receita de migração corresponde aos novos projetos do mês. A receita de suporte corresponde ao número acumulado de clientes multiplicado pela mensalidade. As saídas incluem custos fixos, infraestrutura, custos variáveis dos projetos e a estimativa de tributos.

| Mês | Clientes ativos | Novos projetos | Migração | Suporte | Entradas | Saídas | Resultado | Saldo final |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 1 | R$ 2.098,40 | R$ 120,00 | R$ 2.218,40 | R$ 9.145,58 | -R$ 6.927,18 | -R$ 6.927,18 |
| 2 | 2 | 1 | R$ 2.098,40 | R$ 240,00 | R$ 2.338,40 | R$ 9.152,78 | -R$ 6.814,38 | -R$ 13.741,56 |
| 3 | 4 | 2 | R$ 4.196,80 | R$ 480,00 | R$ 4.676,80 | R$ 9.773,09 | -R$ 5.096,29 | -R$ 18.837,85 |
| 4 | 6 | 2 | R$ 4.196,80 | R$ 720,00 | R$ 4.916,80 | R$ 9.787,49 | -R$ 4.870,69 | -R$ 23.708,54 |
| 5 | 8 | 2 | R$ 4.196,80 | R$ 960,00 | R$ 5.156,80 | R$ 9.801,89 | -R$ 4.645,09 | -R$ 28.353,63 |
| 6 | 10 | 2 | R$ 4.196,80 | R$ 1.200,00 | R$ 5.396,80 | R$ 9.816,29 | -R$ 4.419,49 | -R$ 32.773,12 |
| 7 | 12 | 2 | R$ 4.196,80 | R$ 1.440,00 | R$ 5.636,80 | R$ 9.830,69 | -R$ 4.193,89 | -R$ 36.967,01 |
| 8 | 14 | 2 | R$ 4.196,80 | R$ 1.680,00 | R$ 5.876,80 | R$ 9.845,09 | -R$ 3.968,29 | -R$ 40.935,30 |
| 9 | 16 | 2 | R$ 4.196,80 | R$ 1.920,00 | R$ 6.116,80 | R$ 9.859,49 | -R$ 3.742,69 | -R$ 44.677,99 |
| 10 | 18 | 2 | R$ 4.196,80 | R$ 2.160,00 | R$ 6.356,80 | R$ 9.873,89 | -R$ 3.517,09 | -R$ 48.195,08 |
| 11 | 20 | 2 | R$ 4.196,80 | R$ 2.400,00 | R$ 6.596,80 | R$ 9.888,29 | -R$ 3.291,49 | -R$ 51.486,57 |
| 12 | 25 | 5 | R$ 10.492,00 | R$ 3.000,00 | R$ 13.492,00 | R$ 11.742,00 | R$ 1.750,00 | -R$ 49.736,57 |

O saldo final de cada mês corresponde ao saldo inicial somado ao resultado daquele mês. O saldo inicial do primeiro mês é zero.

### 6.3 Resultado da projeção

| Indicador | Total em 12 meses |
|---|---:|
| Receita de migração | R$ 52.460,00 |
| Receita de suporte | R$ 16.320,00 |
| **Entradas totais** | **R$ 68.780,00** |
| Custos fixos | R$ 99.686,88 |
| Infraestrutura | R$ 2.702,88 |
| Custos variáveis | R$ 12.000,00 |
| Tributos estimados | R$ 4.126,81 |
| **Saídas totais** | **R$ 118.516,57** |
| **Resultado acumulado** | **-R$ 49.736,57** |

Nesse cenário, o resultado mensal melhora conforme a base de clientes cresce e torna-se positivo no mês 12. Entretanto, o saldo acumulado permanece negativo ao fim do período, pois os resultados dos meses anteriores ainda não foram recuperados.

A maior necessidade acumulada de caixa é de aproximadamente **R$ 51.486,57**, no mês 11. Portanto, se a empresa realmente operasse nessas condições e começasse sem recursos, precisaria de capital de giro para cobrir os déficits dos primeiros meses.

A projeção é uma simulação acadêmica baseada nas premissas listadas. O resultado depende especialmente da conquista de clientes no ritmo previsto, da contratação do suporte por todos eles e da manutenção dos custos estimados. Os valores devem ser revistos quando essas premissas forem validadas.
