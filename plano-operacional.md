# Plano Operacional

## Estrutura organizacional

A ConfiNuvem adota uma estrutura funcional enxuta, organizada conforme as principais atividades necessárias à operação. As áreas representam responsabilidades de trabalho, não departamentos com equipes exclusivas. Como a empresa está em fase inicial, uma mesma pessoa pode acumular mais de uma função.

```mermaid
flowchart TD
    G["Gestão"]
    G --> C["Comercial"]
    G --> T["Técnica"]
    G --> A["Administrativa"]
    T --> M["Migração e infraestrutura"]
    T --> S["Monitoramento, segurança e backup"]
```

| Área | Responsabilidades principais |
|---|---|
| **Gestão** | Planejamento, coordenação das atividades, acompanhamento dos resultados e tomada de decisões. |
| **Comercial** | Relacionamento com clientes, identificação de necessidades, apresentação dos serviços e alinhamento das propostas. |
| **Técnica** | Avaliação dos ambientes, planejamento e execução das migrações, infraestrutura, segurança, backup, monitoramento, capacitação e suporte técnico. |
| **Administrativa** | Organização dos recursos, controles financeiros e apoio administrativo à operação. |

## Matriz de responsabilidades

A matriz apresenta duas funções centrais para a operação. Elas descrevem atribuições e não representam, necessariamente, cargos exclusivos ou pessoas previamente designadas.

| Atividade | Gestor/Coordenador | Responsável Técnico |
|---|---|---|
| Planejamento e organização da empresa | Responsável | Consultado |
| Relacionamento e alinhamento com o cliente | Responsável | Apoio técnico |
| Avaliação do ambiente do cliente | Coordena o contato e acompanha | Responsável |
| Elaboração do plano de migração | Acompanha e alinha o escopo com o cliente | Responsável |
| Aprovação do planejamento | Coordena a validação com o cliente | Apresenta e esclarece os aspectos técnicos |
| Execução e verificação da migração | Acompanha o andamento | Responsável |
| Segurança, backup e infraestrutura | Acompanha necessidades e prioridades | Responsável |
| Capacitação da equipe do cliente | Coordena o alinhamento | Responsável pelo conteúdo técnico |
| Suporte e ocorrências pós-migração | Coordena o relacionamento e prioridades | Analisa e executa as ações técnicas |

A aprovação do plano de migração cabe ao cliente. O Gestor/Coordenador organiza essa validação, enquanto o Responsável Técnico elabora o plano e esclarece seus aspectos técnicos.

## Fluxograma do processo de migração

O fluxo abaixo representa uma contratação integrada das etapas de migração. A ConfiNuvem também permite contratar serviços individualmente ou em combinações diferentes; nesses casos, o processo é ajustado ao escopo acordado.

```mermaid
flowchart TD
    A["Início: contratação do serviço integrado"] --> B["Avaliação do ambiente"]
    B --> C["Elaboração do plano de migração"]
    C --> D{"Cliente aprovou o planejamento?"}
    D -->|"Não"| E["Revisar o plano conforme o retorno do cliente"]
    E --> C
    D -->|"Sim"| F["Execução da migração"]
    F --> G["Verificação dos resultados"]
    G --> H{"Capacitação foi contratada?"}
    H -->|"Sim"| I["Capacitação da equipe do cliente"]
    H -->|"Não"| J{"Suporte pós-migração foi contratado?"}
    I --> J
    J -->|"Sim"| K["Suporte pós-migração"]
    J -->|"Não"| L["Encerramento do serviço"]
    K --> L
```

O processo segue o [Protocolo de Migração e Atividades-Chave](protocolo-de-migracao-e-atividades-chave.md), que detalha os serviços, suas entregas e as condições de contratação. A capacitação e o suporte pós-migração aparecem como etapas condicionais porque podem ser contratados separadamente.
