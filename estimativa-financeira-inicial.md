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

| Item | Referência | Classificação | Custo mensal no cenário de 4 clientes |
|---|---|---|---:|
| GitHub Free | 4 integrantes | Sem custo | R$ 0,00 |
| VPS AWS Lightsail | Linux, 4 GB RAM, 2 vCPU, 80 GB SSD e 4 TB de transferência | Fixo compartilhado | R$ 133,03 |
| AWS S3 Standard | 312 GB × US$ 0,0405/GB-mês | Variável por volume armazenado | R$ 70,04 |
| AWS Secrets Manager | 10 segredos × US$ 0,40/mês | Variável por quantidade de segredos | R$ 22,17 |
| Prometheus, Grafana, OpenTelemetry, Restic, OpenTofu e Ansible Core | Software sem custo de licença | Sem custo de licença | R$ 0,00 |
| **Total estimado para quatro clientes** | | | **R$ 225,24/mês** |

No cenário de quatro clientes, a infraestrutura mensal é composta por **R$ 133,03 de custo fixo compartilhado** (VPS) e **R$ 92,21 de componentes variáveis** (S3 e Secrets Manager). O valor anual de referência, mantendo quatro clientes e o mesmo consumo durante os 12 meses, é de **R$ 2.702,88**.

A VPS de 4 GB é uma referência inicial para uma operação pequena e permanece como custo fixo enquanto a capacidade contratada atender à operação. O consumo de CPU, memória, disco e telemetria deve ser acompanhado para verificar quando será necessário ampliar o plano. Os custos de S3 e Secrets Manager variam conforme o armazenamento e a quantidade de segredos de cada ambiente.

## 4. O que não está incluído na estimativa de infraestrutura

- Requisições, recuperação, restauração, transferência excedente e impostos da AWS.
- Aumento do volume de backups ou da retenção.
- Hospedagem, banco de dados e domínio da plataforma própria ConfiNuvem, caso não sejam atendidos pela VPS estimada.
- Horas de implantação, análise humana, suporte e administração.
- Custos fixos gerais já registrados no plano de marketing.

O plano de marketing registra custo fixo total de R$ 8.307,24/mês. Esse valor não inclui a VPS compartilhada. Na projeção de fluxo de caixa, a VPS (R$ 133,03/mês) é tratada como infraestrutura fixa, enquanto S3 e Secrets Manager são tratados como custos variáveis e dimensionados conforme a quantidade de clientes ativos. A equipe deve confirmar se os R$ 150,00 previstos para licenças de software já contemplam algum item desta estimativa, evitando duplicidade.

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
- **Custo variável por projeto:** R$ 480,00 por nova migração, conforme a estimativa do plano de marketing.
- **Suporte pós-migração:** R$ 120,00 por cliente ativo ao mês. A projeção considera que todos os clientes contratam o serviço a partir do mês da migração e permanecem na base nos meses seguintes. A adesão integral é uma hipótese do cenário, não uma garantia de contratação.
- **Custos fixos:** R$ 8.307,24 por mês, conforme o plano de marketing. Incluem pró-labore dos quatro sócios e INSS sobre o pró-labore.
- **Infraestrutura fixa:** R$ 133,03 por mês, referente à VPS AWS Lightsail compartilhada.
- **Infraestrutura variável:** S3 e Secrets Manager somam R$ 92,21 no cenário de quatro clientes. Para a simulação, utiliza-se a média de R$ 23,0525 por cliente ativo/mês, recalculada conforme a quantidade de clientes. O consumo real depende do volume armazenado e da quantidade de segredos.
- **Reserva operacional variável:** o valor antes apresentado separadamente como estimativa proporcional à receita foi incorporado aos custos variáveis, preservando a premissa e os totais correspondentes da projeção anterior. Essa reserva não é apresentada como tributo nem representa apuração fiscal.
- **Composição dos custos variáveis:** custo por projeto novo + infraestrutura variável por cliente ativo + reserva operacional proporcional às entradas. Os valores mensais são arredondados para centavos.
- **Trabalho humano no suporte:** a referência de uma hora mensal por cliente (R$ 24,72) é uma alocação do esforço da equipe para formação do preço. Não é adicionada novamente como saída de caixa, pois o pró-labore já está incluído nos custos fixos.
- **Taxa de cartão:** não incluída, pois não se presume que todas as vendas serão recebidas por cartão.
- **Investimento inicial, inadimplência e variação de datas de recebimento/pagamento:** não considerados.

### 6.2 Entradas, saídas e ponto de equilíbrio mensal

A receita de migração corresponde aos novos projetos do mês. A receita de suporte corresponde ao número acumulado de clientes multiplicado pela mensalidade. Os custos variáveis reúnem os custos dos novos projetos, a infraestrutura variável dos clientes ativos e a reserva operacional proporcional à receita. A VPS é apresentada separadamente por ser um custo fixo compartilhado.

| Mês | Clientes ativos | Novos projetos | Migração | Suporte | Entradas | Custos fixos | VPS fixa | Custos variáveis | Saídas | Resultado mensal | Saldo acumulado | Marco |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 1 | 1 | R$ 2.098,40 | R$ 120,00 | R$ 2.218,40 | R$ 8.307,24 | R$ 133,03 | R$ 636,15 | R$ 9.076,42 | -R$ 6.858,02 | -R$ 6.858,02 | |
| 2 | 2 | 1 | R$ 2.098,40 | R$ 240,00 | R$ 2.338,40 | R$ 8.307,24 | R$ 133,03 | R$ 666,40 | R$ 9.106,67 | -R$ 6.768,27 | -R$ 13.626,29 | |
| 3 | 4 | 2 | R$ 4.196,80 | R$ 480,00 | R$ 4.676,80 | R$ 8.307,24 | R$ 133,03 | R$ 1.332,82 | R$ 9.773,09 | -R$ 5.096,29 | -R$ 18.722,58 | |
| 4 | 6 | 2 | R$ 4.196,80 | R$ 720,00 | R$ 4.916,80 | R$ 8.307,24 | R$ 133,03 | R$ 1.393,32 | R$ 9.833,59 | -R$ 4.916,79 | -R$ 23.639,37 | |
| 5 | 8 | 2 | R$ 4.196,80 | R$ 960,00 | R$ 5.156,80 | R$ 8.307,24 | R$ 133,03 | R$ 1.453,83 | R$ 9.894,10 | -R$ 4.737,30 | -R$ 28.376,67 | |
| 6 | 10 | 2 | R$ 4.196,80 | R$ 1.200,00 | R$ 5.396,80 | R$ 8.307,24 | R$ 133,03 | R$ 1.514,33 | R$ 9.954,60 | -R$ 4.557,80 | -R$ 32.934,47 | |
| 7 | 12 | 2 | R$ 4.196,80 | R$ 1.440,00 | R$ 5.636,80 | R$ 8.307,24 | R$ 133,03 | R$ 1.574,84 | R$ 10.015,11 | -R$ 4.378,31 | -R$ 37.312,78 | |
| 8 | 14 | 2 | R$ 4.196,80 | R$ 1.680,00 | R$ 5.876,80 | R$ 8.307,24 | R$ 133,03 | R$ 1.635,34 | R$ 10.075,61 | -R$ 4.198,81 | -R$ 41.511,59 | |
| 9 | 16 | 2 | R$ 4.196,80 | R$ 1.920,00 | R$ 6.116,80 | R$ 8.307,24 | R$ 133,03 | R$ 1.695,85 | R$ 10.136,12 | -R$ 4.019,32 | -R$ 45.530,91 | |
| 10 | 18 | 2 | R$ 4.196,80 | R$ 2.160,00 | R$ 6.356,80 | R$ 8.307,24 | R$ 133,03 | R$ 1.756,35 | R$ 10.196,62 | -R$ 3.839,82 | -R$ 49.370,73 | |
| 11 | 20 | 2 | R$ 4.196,80 | R$ 2.400,00 | R$ 6.596,80 | R$ 8.307,24 | R$ 133,03 | R$ 1.816,86 | R$ 10.257,13 | -R$ 3.660,33 | -R$ 53.031,06 | Maior déficit acumulado |
| 12 | 25 | 5 | R$ 10.492,00 | R$ 3.000,00 | R$ 13.492,00 | R$ 8.307,24 | R$ 133,03 | R$ 3.785,83 | R$ 12.226,10 | **R$ 1.265,90** | -R$ 51.765,16 | **Primeiro resultado mensal positivo** |

O resultado mensal corresponde às entradas menos as saídas do próprio mês. O saldo acumulado soma o resultado mensal ao saldo acumulado anterior. Assim, o **equilíbrio operacional mensal é atingido no mês 12**, quando o resultado passa a ser positivo em R$ 1.265,90.

O equilíbrio acumulado, que representa a recuperação dos déficits anteriores, **não é atingido dentro dos 12 meses projetados**. A projeção termina com saldo acumulado negativo de R$ 51.765,16.

### 6.3 Resultado da projeção

| Indicador | Total em 12 meses |
|---|---:|
| Receita de migração | R$ 52.460,00 |
| Receita de suporte | R$ 16.320,00 |
| **Entradas totais** | **R$ 68.780,00** |
| Custos fixos do plano de marketing | R$ 99.686,88 |
| Infraestrutura fixa (VPS) | R$ 1.596,36 |
| Custos variáveis dos projetos | R$ 12.000,00 |
| Infraestrutura variável (S3 e Secrets Manager) | R$ 3.135,11 |
| Reserva operacional variável | R$ 4.126,81 |
| **Custos variáveis totais** | **R$ 19.261,92** |
| **Saídas totais** | **R$ 120.545,16** |
| **Resultado acumulado** | **-R$ 51.765,16** |

A empresa apresenta o primeiro resultado mensal positivo no **mês 12**, mas ainda não recuperou os déficits acumulados. A maior necessidade acumulada de caixa é de aproximadamente **R$ 53.031,06**, no mês 11. Portanto, nesse cenário, a empresa precisaria de capital de giro para cobrir os resultados negativos dos primeiros meses.

A projeção não permite afirmar em qual mês o saldo acumulado se tornará positivo, pois o horizonte termina no mês 12. Para estimar a recuperação integral do investimento e dos déficits, será necessário projetar os meses seguintes com premissas explícitas de aquisição de clientes, permanência no suporte e consumo de infraestrutura.

A simulação depende especialmente da conquista de clientes no ritmo previsto, da contratação do suporte por todos eles e da manutenção dos custos estimados. Os valores devem ser revistos quando essas premissas forem validadas.
