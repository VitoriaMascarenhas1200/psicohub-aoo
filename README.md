# PsicoHub

> Trabalho acadêmico da AV3 de Análise Orientada a Objetos (AOO) · Centro Universitário Jorge Amado · Salvador-BA · 2026

## Descrição da plataforma

O **PsicoHub** é uma plataforma de gestão para psicólogos e clínicas. Reúne agenda, cadastros, cobrança, notificações e importação de dados em um só lugar.

A inovação central é a **lista de espera com reencaixe automático**: quando um horário é liberado (cancelamento, reserva expirada, oferta recusada), o sistema seleciona os clientes elegíveis da fila, calcula uma pontuação transparente (tempo de espera, urgência administrativa e aderência de disponibilidade) e envia uma oferta com prazo ao candidato de maior pontuação. Cada oferta fica registrada com pontuação, política aplicada e desfecho, o que torna a fila auditável.

Este repositório contém a **modelagem** do sistema (documento, diagramas e script do banco). Não há código de aplicação, e todos os nomes, valores e datas usados nos exemplos são fictícios.

**Vídeo pitch** [assistir no youtube](https://youtu.be/JrEmwhxqUGY)

## Estrutura do repositório

```
.
├── README.md
├── banco/
│   └── psicohub_schema.sql               # Script do banco de dados (MySQL 8)
├── diagramas/
│   ├── atividades/                       # Fluxos com decisões e ramos paralelos: agendamento e reserva; cancelar, reembolsar e reencaixar
│   │   └── diagrama-de-atividades.drawio # Arquivo editável
│   ├── casos-de-uso/                     # O que cada ator faz no sistema, por módulo (56 casos de uso)
│   │   └── casos-de-uso.drawio           # Arquivo editável
│   ├── classe/                           # Classes, atributos e associações, em 10 módulos
│   │   └── diagramas-de-classe.drawio    # Arquivo editável
│   ├── comunicacao/                      # Colaboração entre objetos no cadastro de psicólogo com auditoria
│   │   └── diagrama-de-comunicacao.drawio # Arquivo editável
│   ├── contexto/                         # Fronteira do sistema: atores, provedor de pagamento, serviço de e-mail e temporizador
│   │   └── diagrama-de-contexto.drawio   # Arquivo editável
│   ├── der/                              # Modelo relacional (39 tabelas): visão geral e 9 módulos
│   │   └── der.drawio                    # Arquivo editável
│   ├── maquinas-de-estados/              # Ciclo de vida de agendamento, vaga, oferta e cobrança
│   │   └── maquinas-de-estados.drawio    # Arquivo editável
│   ├── objetos/                          # Instâncias em 3 cenários fictícios: agendamento, reencaixe e cobrança
│   │   └── diagramas-de-objetos.drawio   # Arquivo editável
│   ├── pacotes/                          # Organização em 4 camadas: apresentação, aplicação, domínio e infraestrutura
│   │   └── diagrama-de-pacotes.drawio    # Arquivo editável
│   └── sequencia/                        # Mensagens no tempo: reencaixe, agendar, pagar e cancelar com reembolso
│       └── diagramas-de-sequencia.drawio # Arquivo editável
├── docs/
│   ├── AV3 - AOO - PsicoHub.docx         # Dossiê (arquivo editável)
│   └── AV3 - AOO - PsicoHub.pdf          # Dossiê (PDF para leitura)
│   └── Relatório - .relatório.docx       # Relatório (PDF para leitura)
│   └── Relatório - relatório.pdf         # Relatório (arquivo editável)

└── pitch/                                # Apresentação de pitch (5 minutos)
```


## Documento

O dossiê completo está em [`docs/`](docs/), em dois formatos: [PDF](docs/AV3%20-%20AOO%20-%20PsicoHub.pdf) para leitura e [DOCX](docs/AV3%20-%20AOO%20-%20PsicoHub.docx) para edição. Ele descreve:

- Problema, objetivos, escopo, riscos e capacidades
- Requisitos funcionais, requisitos não funcionais e regras de negócio
- Histórias de usuário, critério de aceite e casos de uso
- Modelos do sistema: classes, objetos, sequência, comunicação, atividades e máquina de estados
- Arquitetura: pacotes, componentes e implantação
- Persistência: DER, mapeamento classe-tabela e dicionário de dados
- Qualidade (ISO/IEC 25010 e 25019), matriz de rastreabilidade e verificação de consistência
- Estimativa por pontos de casos de uso, evolução do produto e conclusão

## Módulos dos casos de uso

| Módulo | Casos de uso |
|---|---|
| Identidade, acesso e administração | UC-01 a UC-09 |
| Psicólogos e clientes (cadastros) | UC-10 a UC-17 |
| Agenda e atendimento | UC-18 a UC-25 |
| Lista de espera e reencaixe (inovação) | UC-26 a UC-37 |
| Notificações | UC-38 a UC-42 |
| Financeiro, assinatura e pagamento | UC-43 a UC-51 |
| Organização e importação de dados | UC-52 a UC-56 |

## Diagramas de classes e de objetos

**Classes** (`diagramas/classe/`):

1. Identidade, acesso e administração
2. Cadastros (psicólogos e clientes)
3. Agenda e atendimento
4. Lista de espera e reencaixe
5. Padrão Strategy na priorização
6. Notificações
7. Assinatura e faturamento
8. Pagamentos e reembolso
9. Parâmetros financeiros
10. Importação de dados

**Objetos** (`diagramas/objetos/`):

1. Identidade, cadastros e agendamento confirmado
2. Cancelamento e reencaixe
3. Cobrança, pagamento e reembolso

## DER

Diagramas em `diagramas/der/` e script de criação em [`banco/psicohub_schema.sql`](banco/psicohub_schema.sql).

| DER | Módulo |
|---|---|
| 01 | Visão geral por módulo |
| 02 | Identidade, acesso e administração |
| 03 | Cadastros (psicólogos e clientes) |
| 04 | Agenda e atendimento |
| 05 | Lista de espera e reencaixe |
| 06 | Notificações |
| 07 | Assinatura e faturamento |
| 08 | Pagamentos e reembolso |
| 09 | Parâmetros financeiros |
| 10 | Importação de dados |

## Arquivos editáveis

| Arquivo | O que é |
|---|---|
| [`docs/AV3 - AOO - PsicoHub.docx`](docs/AV3%20-%20AOO%20-%20PsicoHub.docx) | Dossiê em Word |
| [`docs/Relatório - AOO - Relatório - AOO.docx`](docs/Relatório%20-%20AOO%20.docx) | Relatório em Word |
| [`banco/psicohub_schema.sql`](banco/psicohub_schema.sql) | Script do banco de dados |
| `diagramas/**/*.drawio` | Todos os diagramas, abertos no draw.io |

## Checklist

- [x] Todos os requisitos possuem identificador e critério de aceite
- [x] Os atores e casos de uso estão definidos e especificações
- [x] O diagrama de classes apresenta atributos, operações, visibilidades e multiplicidades
- [x] Os diagramas de sequência correspondem aos casos de uso
- [x] O diagrama de estados representa um ciclo de vida relevante
- [x] Pacotes, componentes e implantação possuem dependências coerentes
- [x] A persistência corresponde ás classes e associações 
- [x] A matriz de rastreabilidade não possui elementos órfãos
- [x] As normas retiradas foram tratadas historicamente e as atuais foram aplicadas
- [x] Os arquivos editáveis estão organizados no repositório
- [x] O pitch possui pelo menos dois alunos falando
- [x] Dossiê, diagramas e vídeo apresentam a mesma solução


## Artefatos obrigatórios

| Artefato | Onde está | Situação |
|---|---|---|
| Documento de visão (problema, objetivos, escopo, riscos, capacidades) | Dossiê, capítulo 1 | Pronto |
| Atores e partes interessadas | Dossiê, seção 7.2 | Pronto |
| Glossário | Dossiê, capítulo 8 | Pronto |
| Requisitos funcionais (56) | Dossiê, capítulo 11 | Pronto |
| Requisitos não funcionais (17) | Dossiê, capítulo 12 | Pronto |
| Regras de negócio (41) | Dossiê, capítulo 13 | Pronto |
| Histórias de usuário | Dossiê, capítulo 14 | Pronto |
| Diagrama de contexto | Dossiê e `diagramas/contexto/` | Pronto |
| Diagramas de casos de uso | Dossiê, seção 16.1 e `diagramas/casos-de-uso/` | Pronto |
| Especificação de casos de uso (56) | Dossiê, seção 16.2 | Pronto |
| Diagramas de classes (10 módulos) | Dossiê, seção 17.1 e `diagramas/classe/` | Pronto |
| Diagramas de objetos (3 cenários) | Dossiê, seção 17.3 e `diagramas/objetos/` | Pronto |
| Diagramas de sequência | Dossiê, seção 17.4 e `diagramas/sequencia/` | Pronto |
| Diagrama de comunicação | Dossiê, seção 17.5 e `diagramas/comunicação/` | Pronto |
| Diagramas de atividades | Dossiê, seção 17.6 e `diagramas/atividades/` | Pronto |
| Máquinas de estados | Dossiê, seção 17.7 e `diagramas/maquinas-de-estados/` | Pronto |
| Princípios de OO e padrões de projeto | Dossiê, seção 17.8 | Pronto |
| Diagrama de pacotes | Dossiê, seção 18.1 e `diagramas/pacotes/` | Pronto |
| Diagramas de componentes e de implantação | Dossiê, seções 18.2 e 18.3 | Pronto |
| DER (visão geral e 9 módulos) | Dossiê, seção 19.1 e `diagramas/der/` | Pronto |
| Dicionário de dados (39 tabelas) | Dossiê, seção 19.2 | Pronto |
| Script do banco de dados | `banco/psicohub_schema.sql` | Pronto |
| Plano de qualidade e normas (ISO) | Dossiê, capítulo 20 | Pronto |
| Matriz de rastreabilidade e verificação de consistência | Dossiê, capítulo 21 | Pronto |
| Vídeo pitch (5 minutos) | `pitch/` | Pronto |

## Equipe

| Integrante | Função |
|---|---|
| Cauã Reis Pereira Pinto | Arquitetura do sistema e modelo de domínio |
| Filipe Araújo de Sousa | Gravação do vídeo pitch |
| Leandro de Jesus Teixeira Junior | Gravação do vídeo pitch |
| Marco Antônio Veloso Sousa | Modelagem de comportamento e banco de dados |
| Vitoria Alves Mascarenhas Santana | Coordenação do projeto, requisitos e modelagem de dados |

## Ferramentas usadas

- **draw.io (diagrams.net)** para todos os diagramas (arquivos `.drawio`)
- **UML 2** como notação dos diagramas
- **MySQL 8** como banco de dados de referência (script em `banco/`)
- **Git e GitHub** para versionamento
- Editor do dossiê: `google docs`
- Edição de vídeo: `[capcute]`

## Aviso

Projeto exclusivamente acadêmico. Nenhum dado real de pacientes foi utilizado.