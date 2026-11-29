# Acompanhamento pós-migração

## Objetivo

O acompanhamento pós-migração combina uma plataforma própria da ConfiNuvem, verificações automatizadas apoiadas por agentes especializados e análise humana das ocorrências críticas.

A plataforma oferece ao cliente uma visão dinâmica do estado do ambiente acompanhado. A equipe da ConfiNuvem, por sua vez, atua de maneira proativa quando os indicadores apontam situações que exigem atenção.

Este documento descreve o escopo funcional inicial. Não define fornecedores, tecnologias, frequência contratual de verificações, planos comerciais, preços ou níveis de serviço.

## Indicadores acompanhados

O conjunto inicial de indicadores contempla:

1. **Estado dos backups:** últimas execuções, falhas identificadas e situação geral.
2. **Disponibilidade dos serviços:** estado dos serviços acompanhados e períodos de indisponibilidade.
3. **Uso de armazenamento:** espaço utilizado e evolução do consumo.
4. **Alertas de segurança:** ocorrências relevantes identificadas pelas ferramentas utilizadas no ambiente.
5. **Histórico de ocorrências:** registro de falhas, alertas, análises e ações realizadas.

Essa lista representa o escopo inicial e poderá ser ampliada conforme as necessidades dos clientes e as ferramentas adotadas.

## Arquitetura funcional

O acompanhamento começa nas ferramentas e nos serviços monitorados no ambiente do cliente. Coletores e integrações autorizadas obtêm dessas fontes métricas, eventos e alertas e os encaminham à factory de agentes.

O agente coordenador recebe os dados coletados e distribui as análises entre os agentes especializados. Depois, consolida e classifica os resultados, que alimentam a plataforma ConfiNuvem e, quando necessário, são encaminhados à equipe humana.

```mermaid
flowchart TD
    A["Ferramentas e serviços monitorados<br/>no ambiente do cliente"] --> B["Coletores e integrações autorizadas"]
    B --> C["Agente coordenador"]
    C --> D1["Agente de backups"]
    C --> D2["Agente de disponibilidade"]
    C --> D3["Agente de armazenamento"]
    C --> D4["Agente de segurança"]
    C --> D5["Agente de ocorrências"]
    D1 --> E["Consolidação e classificação<br/>pelo coordenador"]
    D2 --> E
    D3 --> E
    D4 --> E
    D5 --> E
    E --> F["Plataforma ConfiNuvem"]
    E --> G["Equipe humana"]
    G --> F
```

### Componentes

- **Coletores e integrações:** obtêm métricas, eventos e alertas das ferramentas e dos serviços monitorados, por meio de integrações autorizadas.
- **Agentes especializados:** analisam os dados de uma área específica e identificam anomalias, falhas ou situações que merecem atenção.
- **Agente coordenador:** distribui tarefas, consolida resultados, correlaciona ocorrências relacionadas, evita alertas duplicados e determina o encaminhamento adequado.
- **Plataforma ConfiNuvem:** apresenta indicadores, estado do ambiente, alertas, histórico de ocorrências e ações registradas.
- **Equipe humana:** analisa os casos críticos e atua diretamente com o cliente quando a situação exigir intervenção.

As verificações determinísticas e as regras das próprias ferramentas podem identificar condições objetivas. A IA é utilizada onde agrega valor, como interpretação de eventos, investigação e correlação de informações. Nem toda verificação precisa depender de um modelo de IA.

## Fluxo de acompanhamento

O fluxo operacional segue a mesma sequência da arquitetura: os dados são coletados, o coordenador distribui as análises aos agentes especializados e consolida os resultados antes de definir o encaminhamento.

```mermaid
flowchart TD
    A["Coletores obtêm métricas,<br/>eventos e alertas"] --> B["Coordenador distribui<br/>as análises"]
    B --> C["Agentes especializados<br/>analisam os dados"]
    C --> D["Coordenador consolida<br/>e classifica os resultados"]
    D --> E{"Qual é o nível de risco?"}
    E -->|"Informativo ou baixo"| F["Registrar e atualizar indicadores"]
    F --> G{"Há correção autorizada<br/>de baixo risco?"}
    G -->|"Sim"| H["Executar correção permitida"]
    G -->|"Não"| I["Manter registro e acompanhar"]
    H --> J["Registrar resultado"]
    I --> J
    E -->|"Alto ou crítico"| K["Encaminhar para análise humana"]
    K --> L["Equipe avalia e define a ação"]
    L --> M["Contato proativo com o cliente,<br/>quando necessário"]
    J --> N["Atualizar plataforma e histórico"]
    M --> N
```

O acompanhamento automatizado pode identificar e tratar ocorrências de menor risco dentro das permissões estabelecidas. Situações críticas são encaminhadas à equipe, que avalia o contexto e decide como agir.

## Níveis de tratamento

| Nível | Tratamento previsto | Exemplos |
|---|---|---|
| Informativo | Registro e atualização dos indicadores | Backup concluído ou variação normal de armazenamento |
| Baixo | Diagnóstico automatizado e, quando houver procedimento autorizado, correção reversível | Falha isolada em uma verificação ou alerta temporário |
| Alto | Investigação automatizada e encaminhamento para a equipe | Falhas recorrentes de backup ou instabilidade de serviço |
| Crítico | Análise humana e atuação proativa | Risco de perda de dados, incidente de segurança ou indisponibilidade grave |

A classificação deve considerar o impacto e a recorrência da ocorrência, não apenas o alerta isolado emitido por uma ferramenta.

## Limites de autonomia e segurança

Os agentes operam com permissões delimitadas:

| Ação | Regra |
|---|---|
| Consultar métricas, eventos e registros | Permitida automaticamente |
| Gerar diagnósticos e relatórios | Permitida automaticamente |
| Classificar e registrar ocorrências | Permitida automaticamente |
| Executar correções reversíveis de baixo risco | Permitida somente quando previamente autorizada |
| Alterar configurações sensíveis | Exige aprovação humana |
| Excluir ou modificar dados | Exige aprovação humana |
| Executar ações com risco relevante de indisponibilidade | Exige aprovação humana |

As decisões e ações devem deixar um registro de auditoria que permita identificar o agente responsável, a ocorrência analisada, a decisão tomada e o resultado da ação.

## Modelo de atuação da equipe

O acompanhamento combina automação contínua com análise humana periódica das ocorrências mais críticas. A equipe não precisa acompanhar manualmente cada indicador o tempo todo: os agentes fazem a triagem inicial e encaminham os casos que exigem avaliação humana.

Quando necessário, a ConfiNuvem entra em contato com o cliente de maneira proativa, informa a situação identificada e conduz os próximos passos. A frequência de verificações, os horários de atendimento e eventuais prazos de resposta ainda deverão ser definidos em etapas posteriores, com base nas ferramentas, nos custos e na capacidade operacional da equipe.

## Relação com a plataforma

A plataforma não é apenas um painel de consulta. Ela dá transparência ao acompanhamento realizado pela ConfiNuvem e deve apresentar, de maneira clara:

- Estado atual dos indicadores acompanhados.
- Alertas e ocorrências identificadas.
- Classificação e situação de cada ocorrência.
- Histórico de análises e ações realizadas.
- Informações sobre ocorrências encaminhadas à equipe humana.

## Pontos ainda não definidos

As decisões abaixo dependem da seleção de ferramentas e do levantamento de custos:

- Ferramentas e serviços de monitoramento e integração.
- Tecnologias utilizadas para implementar a factory e a plataforma.
- Frequência e periodicidade das verificações automatizadas.
- Critérios operacionais detalhados para classificação e escalonamento.
- Custos de hospedagem, armazenamento, processamento e consumo de IA.
- Esforço humano necessário para acompanhar e resolver ocorrências.
- Modelo comercial, periodicidade de cobrança e preço da assinatura.
