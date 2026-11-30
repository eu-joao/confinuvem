# Plano de Negócios

## Nome do projeto/empresa

ConfiNuvem

**Slogan:** Confiança na nuvem

**Equipe:** João Augusto Silva de Araújo, Miguel Rodrigo da Silva Normando, Pedro Henrique de Sousa Dantas Gomes e Wesley Trajano Cardoso do Carmo.

![Logomarca da ConfiNuvem](imagens/logo-confinuvem.jpg)

O plano de marketing (identidade visual, precificação, distribuição e promoção) está em [plano-de-marketing.md](plano-de-marketing.md).

## Missão, visão e competência essencial

**Missão:** Oferecer serviços de avaliação, planejamento e execução da migração de bancos de dados e documentos internos para a nuvem, além de capacitação e suporte pós-migração, com foco em segurança, confiabilidade e redundância.

**Visão:** Ser referência em serviços de migração segura e modernização de sistemas internos para nuvem, com uma oferta que permita contratações por etapa ou de forma integrada.

**Competência essencial:** Abordagem com ferramentas de segurança, suporte remoto pós-migração, capacitação de funcionários, processo simplificado e confiável na digitalização e modernização de sistemas internos da empresa.

## Análise do ambiente geral

**Aspecto econômico:** o mercado brasileiro de computação em nuvem está em forte expansão, tendo movimentado R$ 85 bilhões em 2025 (alta de 35,5%), com a Brasscom projetando R$ 765,6 bilhões em aportes no setor entre 2026 e 2029 (BRASSCOM, 2026). O mercado brasileiro de TI como um todo atingiu US$ 67,8 bilhões em 2025, ante US$ 58,6 bilhões em 2024 (ASSOCIAÇÃO BRASILEIRA DAS EMPRESAS DE SOFTWARE, 2026). Esse cenário de expansão favorece a demanda por serviços de consultoria em migração para nuvem.

**Aspecto político-legal:** a Lei Geral de Proteção de Dados (Lei nº 13.709/2018) entrou em fase de fiscalização mais rigorosa: em fevereiro de 2026 a Lei nº 15.352/2026 transformou a Autoridade Nacional de Proteção de Dados (ANPD) em agência reguladora com poder de polícia administrativa, e em junho de 2026 a autoridade abriu 19 novos processos sancionadores de uma só vez (AUTORIDADE NACIONAL DE PROTEÇÃO DE DADOS, 2026). Em contrapartida, a Resolução CD/ANPD nº 2/2022 concede tratamento diferenciado a agentes de pequeno porte, dispensando-os, por exemplo, da obrigatoriedade de indicar encarregado de dados (AUTORIDADE NACIONAL DE PROTEÇÃO DE DADOS, 2022). Esse ambiente regulatório reforça a necessidade de empresas — sobretudo pequenas — adequarem o tratamento e a guarda de dados pessoais ao migrarem para a nuvem.

**Aspecto tecnológico/sociocultural:** parte significativa das micro, pequenas e médias empresas brasileiras ainda mantém processos pouco digitalizados: 39% delas (cerca de 7,5 milhões) realizam controles financeiros manuais, em planilhas dispersas ou em papel (CONTA SIMPLES; VISA, 2025 apud STARTUPS.COM.BR, 2025). Em contrapartida, pesquisa da Microsoft aponta que 93% das PMEs aceleraram sua digitalização desde a pandemia (MICROSOFT, 2025 apud STARTUPS.COM.BR, 2025). Esse contraste evidencia tanto a demanda represada por modernização quanto a urgência de segurança e redundância no tratamento de documentos ainda físicos.

## Clientes em potencial

Pequenas empresas que possuem bancos de dados e documentos internos e precisam avaliar seu ambiente, planejar ou executar uma migração para a nuvem, capacitar suas equipes ou obter suporte após a migração.

## Concorrentes em potencial (tabela)

| Concorrente | Preço da migração | Capacitação incluída | Suporte pós-migração |
| --- | --- | --- | --- |
| NeonDB | Não há preço público separado para um serviço de migração. A plataforma tem plano Free a US$ 0/mês; os planos pagos seguem cobrança por uso. [[1]](https://neon.tech/pricing) | A documentação oferece métodos e guias de migração, mas não informa treinamento formal incluído. [[2]](https://neon.tech/migration-assistance) | O suporte varia por plano: comunidade no Free, suporte de cobrança no Launch e suporte Standard, Business ou Production no Scale. [[1]](https://neon.tech/pricing) |
| Supabase | Não há preço público separado para um serviço de migração. A plataforma oferece Free a US$0/mês, Pro a partir de US$ 25/mês e Team a partir de US$ 599/mês; computação é cobrada por projeto. [[3]](https://supabase.com/pricing) | A empresa disponibiliza guias para migrar de PostgreSQL, Neon, MySQL, MSSQL e outros, mas não indica treinamento formal nos planos comuns. [[4]](https://supabase.com/docs/guides/platform/migrating-to-supabase) | Free inclui suporte da comunidade; Pro inclui suporte por e-mail; Team inclui suporte prioritário e SLAs; Enterprise inclui gerente dedicado, suporte 24/7 e apoio de migração. [[3]](https://supabase.com/pricing) [[5]](https://supabase.com/solutions/enterprise) |

## Fornecedores (tabela)

| Fornecedor | Insumo/Serviço fornecido | Preço de referência | Localização |
| --- | --- | --- | --- |
| GitHub | Repositórios e automação de CI/CD (plano Free e GitHub Actions) | R$ 0,00 no cenário estimado, dentro das cotas gratuitas | Virtual — github.com |
| Amazon Web Services (AWS) — Lightsail | VPS central para Prometheus e Grafana, configuração de 4 GB RAM | R$ 133,03/mês | Virtual — aws.amazon.com/lightsail |
| Amazon Web Services (AWS) — S3 | Armazenamento de backups criptografados por cliente | US$ 0,0405/GB-mês na região São Paulo, conforme estimativa | Virtual — aws.amazon.com/s3 |
| Amazon Web Services (AWS) — Secrets Manager | Gerenciamento de segredos e credenciais | US$ 0,40 por segredo/mês, mais chamadas de API | Virtual — aws.amazon.com/secrets-manager |
| Ferramentas de código aberto | Prometheus, Grafana, OpenTelemetry, Restic, OpenTofu e Ansible Core | R$ 0,00 em licenças; infraestrutura e operação são cobradas à parte | Virtual — documentação oficial dos projetos |

## Análise SWOT

**Forças:** Portfólio organizado em cinco serviços — avaliação, planejamento, execução da migração, capacitação e suporte pós-migração — que podem ser contratados por etapa ou de forma integrada; processo simplificado e abordagem com ferramentas de segurança.

**Fraquezas:** Empresa nova, sem marca consolidada nem histórico de clientes no mercado; equipe enxuta, o que limita a capacidade de atender vários clientes simultaneamente nas fases iniciais; dependência de fornecedores terceirizados de tecnologia, especialmente AWS, com parte dos serviços cotada em dólar e sujeita a variação cambial; ausência de estrutura própria de suporte 24/7 no início da operação.

**Oportunidades:** Demanda por migração para nuvem, avaliação e planejamento de ambientes, capacitação de equipes e suporte pós-migração.

**Ameaças:** Concorrência de plataformas já consolidadas que empacotam migração, segurança e suporte em soluções prontas, como NeonDB e Supabase, além do risco de grandes provedores de nuvem (Google, AWS) passarem a oferecer migração assistida diretamente ao cliente final, dispensando o intermediário; ambiente regulatório mais rigoroso da LGPD, com a ANPD atuando como agência reguladora e ampliando a fiscalização, o que eleva o custo de conformidade da consultoria; ameaças de cibersegurança (ransomware, vazamento de dados) que podem gerar responsabilização contratual da empresa perante os clientes; instabilidade cambial que encarece o custo dos fornecedores internacionais contratados.

## Plano de ação 5W2H

Baseado no Protocolo de Migração e correções:

- **What (O quê):** Oferta de cinco serviços: avaliação do ambiente, planejamento da migração, execução da migração, capacitação da equipe e suporte pós-migração. Os serviços podem ser contratados individualmente ou em conjunto, conforme as necessidades do cliente.
- **Why (Por quê):** Permitir que pequenas empresas contratem as etapas de que precisam, mantendo segurança, confiabilidade e redundância durante a migração e no uso do ambiente em nuvem.
- **Where (Onde):** Servidores online com mecanismos de segurança e redundância.
- **When (Quando):** Conforme cronograma elaborado no planejamento.
- **Who (Quem):** Equipe de consultoria, fornecedores Google e AWS, funcionários internos (capacitação).
- **How (Como):**
    1. **Avaliação do ambiente:** levantamento dos bancos de dados, documentos, infraestrutura e necessidades do cliente.
    2. **Planejamento da migração:** definição da estratégia, dos recursos necessários e do cronograma.
    3. **Execução da migração:** transferência dos dados e documentos previstos no planejamento aprovado.
    4. **Capacitação da equipe:** orientação sobre utilização do ambiente e boas práticas de segurança.
    5. **Suporte pós-migração:** acompanhamento e auxílio conforme o escopo acordado.
- **How much (Quanto):** Orçamento interno da empresa e remuneração via pró-labore. Custo fixo mensal estimado de R$ 8.307,24 (administrativas R$ 710,00; marketing R$ 400,00; pró-labore de 4 sócios a R$ 1.621,00 mais INSS de 11%, R$ 7.197,24), capacidade de 336 h produtivas por mês e preço da hora básica de R$ 52,46 (markup de 30%). Detalhes em [plano-de-marketing.md](plano-de-marketing.md).

## Referências bibliográficas

AMAZON WEB SERVICES. *AWS Lightsail — preços*. Disponível em: <https://aws.amazon.com/lightsail/pricing/>. Acesso em: 29 nov. 2026.

AMAZON WEB SERVICES. *AWS S3 — preços*. Disponível em: <https://aws.amazon.com/s3/pricing/>. Acesso em: 29 nov. 2026.

AMAZON WEB SERVICES. *AWS Secrets Manager — preços*. Disponível em: <https://aws.amazon.com/secrets-manager/pricing/>. Acesso em: 29 nov. 2026.

GITHUB. *Planos e preços*. Disponível em: <https://github.com/pricing>. Acesso em: 29 nov. 2026.


AMAZON WEB SERVICES. *AWS Database Migration Service*: pricing. Disponível em: <https://aws.amazon.com/dms/pricing/>. Acesso em: 21 set. 2026.

ASSOCIAÇÃO BRASILEIRA DAS EMPRESAS DE SOFTWARE (ABES). *Evolução e maturidade*: ABES revela novos dados do estudo Mercado Brasileiro de Software 2026. Disponível em: <https://abes.org.br/evolucao-e-maturidade-abes-revela-novos-dados-do-estudo-mercado-brasileiro-de-software-2026/>. Acesso em: 21 set. 2026.

AUTORIDADE NACIONAL DE PROTEÇÃO DE DADOS (ANPD). *Resolução CD/ANPD nº 2*, de 27 de janeiro de 2022. Aprova o regulamento de aplicação da Lei Geral de Proteção de Dados Pessoais (LGPD) para os agentes de tratamento de pequeno porte. Diário Oficial da União, Brasília, DF, 28 jan. 2022.

AUTORIDADE NACIONAL DE PROTEÇÃO DE DADOS (ANPD). Fiscalização e nova agenda regulatória em 2026. In: SECUREPRIVACY. *LGPD conformidade*: guia completo 2026. Disponível em: <https://secureprivacy.ai/pt/blog/lgpd-conformidade-guia-completo-2026>. Acesso em: 21 set. 2026.

CAPITAL ABERTO. Alibaba Cloud marca para julho início das operações no Brasil. Disponível em: <https://capitalaberto.com.br/negocios/alibaba-cloud-marca-para-julho-inicio-de-operacao-no-brasil/>. Acesso em: 21 set. 2026.

NEON. *Pricing*. Disponível em: <https://neon.tech/pricing>. Acesso em: 21 set. 2026.

STARTUPS.COM.BR. Menos dívida, mais estratégia: a revolução silenciosa das PMEs e startups brasileiras. Disponível em: <https://startups.com.br/artigo/menos-divida-mais-estrategia-a-revolucao-silenciosa-das-pmes-e-startups-brasileiras/>. Acesso em: 21 set. 2026.

SUPABASE. *Pricing*. Disponível em: <https://supabase.com/pricing>. Acesso em: 21 set. 2026.

VEEAM SOFTWARE. *Veeam pricing*. Disponível em: <https://www.veeam.com>. Acesso em: 21 set. 2026.
