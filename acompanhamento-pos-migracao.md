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

O acompanhamento começa nas ferramentas e nos serviços monitorados no ambiente do cliente. Coletores e integrações autorizadas obtêm dessas fontes métricas, eventos e alertas e os encaminham aos agentes especializados responsáveis por cada domínio.

Cada agente especializado acompanha os indicadores de sua área, identifica anomalias e falhas, realiza análises e pode executar correções de baixo risco previamente autorizadas. Os agentes reportam seus resultados ao agente coordenador, que supervisiona a operação, ajusta prioridades, distribui orientações e coordena ações que envolvam diferentes domínios. Também consolida informações para a plataforma ConfiNuvem e encaminha à equipe humana as situações que exigem intervenção.

O coordenador, portanto, não precisa intermediar toda a coleta ou análise: os agentes especializados atuam diretamente em seus domínios, dentro das permissões estabelecidas, enquanto o coordenador mantém a visão integrada da operação.

```mermaid
flowchart TD
    A["Ferramentas e serviços monitorados<br/>no ambiente do cliente"] --> B["Coletores e integrações autorizadas"]
    B --> C1["Agente de backups"]
    B --> C2["Agente de disponibilidade"]
    B --> C3["Agente de armazenamento"]
    B --> C4["Agente de segurança"]
    B --> C5["Agente de ocorrências"]
    C1 -->|"Relata resultados"| D["Agente coordenador"]
    C2 -->|"Relata resultados"| D
    C3 -->|"Relata resultados"| D
    C4 -->|"Relata resultados"| D
    C5 -->|"Relata resultados"| D
    D -->|"Orienta e coordena"| C1
    D -->|"Orienta e coordena"| C2
    D -->|"Orienta e coordena"| C3
    D -->|"Orienta e coordena"| C4
    D -->|"Orienta e coordena"| C5
    C1 --> E["Plataforma ConfiNuvem"]
    C2 --> E
    C3 --> E
    C4 --> E
    C5 --> E
    D --> E
    D --> F["Equipe humana"]
    F --> E
```

### Componentes

- **Coletores e integrações:** obtêm métricas, eventos e alertas das ferramentas e dos serviços monitorados, por meio de integrações autorizadas, e encaminham os dados aos agentes responsáveis.
- **Agentes especializados:** cada agente acompanha uma área específica, analisa os dados correspondentes, identifica anomalias e falhas, registra ocorrências e executa correções de baixo risco quando houver autorização prévia.
- **Agente coordenador:** supervisiona os agentes especializados, acompanha seus resultados, ajusta prioridades, distribui orientações, correlaciona ocorrências entre diferentes áreas, evita alertas duplicados e coordena ações conjuntas quando necessário.
- **Plataforma ConfiNuvem:** apresenta indicadores, estado do ambiente, alertas, histórico de ocorrências e ações registradas.
- **Equipe humana:** analisa os casos críticos e atua diretamente com o cliente quando a situação exigir intervenção.

As verificações determinísticas e as regras das próprias ferramentas podem identificar condições objetivas. A IA é utilizada onde agrega valor, como interpretação de eventos, investigação e correlação de informações. Nem toda verificação precisa depender de um modelo de IA.

## Fluxo de acompanhamento

O fluxo operacional não é uma sequência em que o coordenador recebe e encaminha individualmente todos os dados. Os coletores encaminham os dados aos agentes especializados, que acompanham seus domínios e tratam as ocorrências dentro de suas permissões. Eles reportam resultados ao coordenador, que supervisiona a operação e coordena ajustes ou ações entre diferentes áreas.

```mermaid
flowchart TD
    A["Coletores obtêm métricas,<br/>eventos e alertas"] --> B["Agentes especializados<br/>acompanham seus domínios"]
    B --> C["Analisar indicadores,<br/>identificar e tratar ocorrências"]
    C --> D["Reportar resultados<br/>ao coordenador"]
    D --> E["Coordenador supervisiona,<br/>correlaciona e ajusta prioridades"]
    E --> F{"É necessária uma ação<br/>coordenada ou escalonamento?"}
    F -->|"Ajuste entre agentes"| G["Coordenador orienta<br/>os agentes envolvidos"]
    G --> B
    F -->|"Alto ou crítico"| H["Encaminhar para análise humana"]
    H --> I["Equipe avalia e define a ação"]
    I --> J["Contato proativo com o cliente,<br/>quando necessário"]
    F -->|"Não"| K["Atualizar plataforma e histórico"]
    J --> K
    C --> L["Registrar ações e resultados"]
    L --> K
```

O acompanhamento automatizado pode identificar e tratar ocorrências de menor risco dentro das permissões estabelecidas. O coordenador pode solicitar análises adicionais ou coordenar ações entre agentes quando uma ocorrência ultrapassar o domínio de um único setor. Situações críticas são encaminhadas à equipe, que avalia o contexto e decide como agir.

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

O acompanhamento combina automação contínua com análise humana periódica das ocorrências mais críticas. A equipe não precisa acompanhar manualmente cada indicador o tempo todo: os agentes fazem a triagem inicial e encaminham os casos que exigem avaliação humana, com supervisão do coordenador.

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
