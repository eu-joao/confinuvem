# Estimativa financeira inicial

> Documento de planejamento. Os valores abaixo são estimativas reproduzíveis com as premissas registradas, não cotações vinculantes nem preços comerciais aprovados.

## 1. Premissas de planejamento

| Premissa | Referência adotada | Observação |
|---|---:|---|
| Equipe | 4 pessoas | Integrantes atuais do projeto; sem novas contratações neste cenário. |
| Clientes | 1, 4 e 10 | Três cenários de crescimento para dimensionar custos. |
| Ambientes monitorados | 1 por cliente | Unidade mínima de planejamento; ambientes adicionais alteram o consumo. |
| Dados originais para backup | 50 GB por cliente | Hipótese de baixo custo para simulação, não uma média comprovada de mercado. |
| Alteração diária dos dados | 1% do volume original | Hipótese simplificadora para estimar crescimento do repositório. |
| Retenção | 30 dias | Backups diários; não inclui retenção mensal/anual de arquivo. |
| Margem técnica | 20% | Reserva para overhead do repositório. |
| Câmbio de referência | US$ 1 = R$ 5,5430 | PTAX de venda de 27/11/2026; referência interna, não taxa garantida na fatura. |
| Região AWS | São Paulo (sa-east-1) | S3 Standard a US$ 0,0405 por GB-mês, conforme referência consultada. |

A hipótese de 50 GB por cliente deve ser substituída por medições dos primeiros ambientes atendidos. O volume real depende do tamanho dos dados, da taxa de alteração, da deduplicação do Restic, da retenção e dos testes de restauração.

### Cálculo do armazenamento

Para cada cliente, a estimativa considera o volume inicial mais 30 dias de alterações diárias, com margem de 20%:

`Repositório estimado = (volume original + volume original × 1% × 30) × 1,20`

No cenário-base de 50 GB:

`(50 + 50 × 0,01 × 30) × 1,20 = 78 GB por cliente`

O valor é uma aproximação de planejamento. A deduplicação do Restic pode reduzir o crescimento efetivo, enquanto retenções maiores, grandes alterações ou dados pouco compressíveis podem elevá-lo.

## 2. Arquitetura inicial de menor custo

| Área | Solução de referência | Tratamento financeiro inicial |
|---|---|---|
| Repositórios e DevOps | GitHub Free | R$ 0 para os quatro integrantes, respeitados os limites do plano. |
| CI/CD e IaC | GitHub Actions, OpenTofu e Ansible Core | Sem servidor permanente dedicado; uso dos runners hospedados pelo GitHub dentro da franquia disponível. |
| Monitoramento e dashboards | Grafana Cloud Free + coletores no ambiente de cada cliente | R$ 0 enquanto ingestão e retenção permanecerem nos limites do plano. Validar isolamento entre clientes e consumo real em piloto. |
| Telemetria | OpenTelemetry | Software sem custo de licença; processamento e backend dependem do volume e do destino. |
| Backup | Restic + AWS S3 Standard | Restic sem licença; armazenamento e operações AWS cobrados por consumo. |
| Segredos | AWS Secrets Manager | Serviço gerenciado, evitando operar inicialmente um cluster próprio de OpenBao. |
| Gerenciamento de segredos futuro | OpenBao | Alternativa open source a reavaliar quando houver capacidade operacional para manter alta disponibilidade e recuperação segura. |

A coleta deve ocorrer nos ambientes dos clientes, com credenciais e permissões segregadas. Para o backup, prever repositórios/buckets e políticas de acesso separados por cliente. Não concentrar dados de clientes em um único conjunto de credenciais compartilhadas.

A estimativa não inclui uma VPS central: a proposta inicial é evitar hospedar Prometheus, Grafana e OpenBao em uma única máquina. O Grafana Cloud Free é uma hipótese de partida, não uma garantia de que o plano gratuito atenderá a todos os clientes. A necessidade de plano pago ou infraestrutura própria só poderá ser decidida após medir ingestão, retenção, isolamento e requisitos de disponibilidade.

## 3. Custos de referência da infraestrutura

| Serviço | Plano/consumo de referência | Custo estimado |
|---|---|---:|
| GitHub | Free, 4 integrantes | R$ 0/mês |
| GitHub | Team, alternativa para 4 integrantes | R$ 88,69/mês (US$ 16); R$ 1.064,26/ano |
| Grafana Cloud | Free, dentro dos limites | R$ 0/mês |
| Grafana Cloud | Pro, valor inicial publicado | A partir de R$ 105,32/mês (US$ 19) + consumo |
| Restic, OpenTelemetry, OpenBao, OpenTofu e Ansible Core | Software open source | R$ 0 em licenças |
| AWS Secrets Manager | 10 segredos a US$ 0,40/segredo/mês | R$ 22,17/mês; R$ 266,04/ano |
| AWS S3 Standard | US$ 0,0405/GB-mês em São Paulo | Variável conforme armazenamento |

O cálculo do Secrets Manager considera dez segredos no total para a operação inicial. Credenciais adicionais por cliente, chamadas de API e outros recursos podem aumentar o custo. A quantidade deve ser revista quando o desenho de isolamento e a gestão de credenciais estiverem definidos.

Não foi aplicado desconto anual ao GitHub Team ou ao Grafana Pro: usar 12 vezes o valor mensal até que uma condição anual específica seja confirmada. O plano gratuito do GitHub e do Grafana não deve ser tratado como ilimitado.

## 4. Cenários de crescimento

Os três cenários abaixo usam 50 GB originais por cliente, resultando em 78 GB estimados de repositório por cliente. O custo do Secrets Manager permanece como hipótese fixa de dez segredos no total; o S3 varia com a quantidade de clientes.

| Cenário | Clientes | Repositório S3 estimado | S3/mês | Secrets Manager/mês | Total/mês | Total/ano |
|---|---:|---:|---:|---:|---:|---:|
| Inicial | 1 | 78 GB | R$ 17,51 | R$ 22,17 | **R$ 39,68** | **R$ 476,16** |
| Base | 4 | 312 GB | R$ 70,04 | R$ 22,17 | **R$ 92,21** | **R$ 1.106,54** |
| Crescimento | 10 | 780 GB | R$ 175,10 | R$ 22,17 | **R$ 197,27** | **R$ 2.367,28** |

O total representa somente armazenamento S3 e dez segredos no Secrets Manager. Não representa o custo total mensal da empresa nem o custo integral do serviço de acompanhamento.

### Sensibilidade ao volume de backup

A tabela mostra como o armazenamento varia se cada cliente tiver 25 GB ou 100 GB de dados originais, mantendo as demais premissas:

| Dados originais por cliente | Repositório estimado por cliente | 1 cliente (mês) | 4 clientes (mês) | 10 clientes (mês) |
|---:|---:|---:|---:|---:|
| 25 GB | 39 GB | R$ 30,93 | R$ 57,19 | R$ 109,72 |
| 50 GB | 78 GB | R$ 39,68 | R$ 92,21 | R$ 197,27 |
| 100 GB | 156 GB | R$ 57,19 | R$ 162,25 | R$ 372,38 |

Os totais da sensibilidade incluem os R$ 22,17/mês estimados para dez segredos. Os valores anuais são a multiplicação do custo mensal por 12, sem reajuste, variação cambial ou crescimento do consumo.

## 5. Classificação preliminar dos custos para rateio

| Item | Classificação inicial | Critério de atribuição |
|---|---|---|
| Armazenamento S3 de backup | Variável por cliente | Medir o armazenamento efetivamente consumido por repositório/cliente. |
| Requisições, recuperação e transferência AWS | Variável por cliente ou por uso | Atribuir conforme logs de cobrança e operações identificáveis. |
| Segredos e chamadas no Secrets Manager | Misto | Segredos exclusivos são diretos; segredos operacionais compartilhados são custo fixo da empresa. |
| GitHub Free | Compartilhado/fixo, sem custo no cenário atual | Ferramenta interna da equipe; reavaliar se houver necessidade de plano pago. |
| Grafana Cloud | Compartilhado e dependente de consumo | Ratear a parcela de plataforma entre clientes e atribuir ingestão/uso quando mensurável. |
| OpenTelemetry, Restic, OpenTofu e Ansible Core | Sem custo de licença | Hospedagem, operação e horas de manutenção devem ser contabilizadas separadamente. |
| Trabalho de implantação, análise e suporte humano | Variável conforme esforço | Registrar horas por cliente; não presumir que agentes eliminam o trabalho humano. |
| Plataforma própria ConfiNuvem | Compartilhado/fixo mais consumo variável | Ainda sem custo de hospedagem definido; depende da arquitetura e do uso. |

A classificação é preliminar e deve ser validada pela equipe na issue #9. Um mesmo fornecedor pode gerar custos de categorias diferentes. O rateio não deve duplicar despesas já incluídas nos custos fixos gerais do plano de negócios.

## 6. Limites da estimativa

Não estão incluídos nos totais dos cenários:

- Requisições S3, transferência de dados, recuperação, restauração, impostos e eventuais ferramentas auxiliares da AWS.
- Consumo de métricas, logs e traces acima dos limites gratuitos do Grafana Cloud.
- Hospedagem, banco de dados, domínio, autenticação e manutenção da plataforma própria ConfiNuvem.
- Infraestrutura de nuvem contratada diretamente pelo cliente.
- Horas de implantação, monitoramento humano, suporte, atendimento a incidentes e administração.
- Segredos adicionais, aumento de chamadas de API e outros recursos AWS.
- Custos fixos gerais da empresa já descritos no plano de marketing.

O plano de marketing registra custo fixo total de R$ 8.307,24/mês. Esse valor não foi somado aos cenários: antes de consolidar o orçamento total, a equipe deve conferir se os R$ 150,00 de licenças de software e outros itens já contemplam alguma ferramenta listada aqui, evitando dupla contabilização.

## 7. Próximas decisões

1. Medir o volume real de dados e a taxa de alteração em um ambiente piloto.
2. Validar os limites do Grafana Cloud Free, incluindo segregação dos dados entre clientes.
3. Definir o número e a finalidade dos segredos e como as credenciais serão isoladas.
4. Confirmar os custos de requisições, transferência e restauração AWS com um teste de backup e restore.
5. Decidir o critério de rateio de cada item na issue #9.
6. Definir escopo, esforço humano, frequência de acompanhamento e níveis de atendimento antes de calcular preço de assinatura na issue #10.

## 8. Fontes de preços e documentação

Valores consultados em 29/11/2026, salvo quando indicada outra data:

- [GitHub — planos e preços](https://github.com/pricing)
- [Grafana Cloud — preços](https://grafana.com/pricing/)
- [Grafana Cloud — planos gratuitos](https://grafana.com/docs/grafana-cloud/account-management/billing-and-usage/)
- [AWS — preços do Amazon S3](https://aws.amazon.com/s3/pricing/)
- [AWS — preços do Secrets Manager](https://aws.amazon.com/secrets-manager/pricing/)
- [Restic — documentação](https://restic.readthedocs.io/)
- [OpenBao — documentação](https://openbao.org/docs/)
- [OpenTelemetry — documentação](https://opentelemetry.io/docs/)
- [Banco Central — histórico de cotações PTAX](https://www.bcb.gov.br/estabilidadefinanceira/historicocotacoes)

O preço S3 de US$ 0,0405/GB-mês em São Paulo foi obtido de consulta à tabela regional de preços da AWS em 12/10/2026. O câmbio de R$ 5,5430 usa a PTAX de venda de 27/11/2026. Ambos devem ser atualizados antes de uma decisão comercial ou contratação.
