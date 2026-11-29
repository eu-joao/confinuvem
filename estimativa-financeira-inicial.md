# Estimativa financeira inicial

> Estimativa de infraestrutura para iniciar a operação da ConfiNuvem com quatro integrantes e quatro clientes. Os valores são referências de planejamento, não cotações vinculantes.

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
| Clientes atendidos | 4 |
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

## 3. Custos mensais estimados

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

## 4. O que não está incluído

- Requisições, recuperação, restauração, transferência excedente e impostos da AWS.
- Aumento do volume de backups ou da retenção.
- Hospedagem, banco de dados e domínio da plataforma própria ConfiNuvem, caso não sejam atendidos pela VPS estimada.
- Horas de implantação, análise humana, suporte e administração.
- Custos fixos gerais já registrados no plano de marketing.

O plano de marketing registra custo fixo total de R$ 8.307,24/mês. Esse valor não foi somado novamente. A equipe deve conferir se os R$ 150,00 previstos para licenças de software já contemplam algum item desta estimativa, evitando duplicidade.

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
