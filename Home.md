# Aegis

> Controle de Acesso à Rede para Infraestruturas Acadêmicas

Aegis é um sistema centralizado de gerenciamento e filtragem de rede distribuída, projetado para aplicar políticas dinâmicas de acesso à internet em laboratórios de informática Linux durante avaliações acadêmicas. É um projeto de conclusão de curso de graduação (TCC) da Universidade Federal de Campina Grande (UFCG), desenvolvido sob a iniciativa Guardians UFCG.

---

## Visão Geral

Aegis endereça as limitações de escalabilidade, manutenibilidade e ponto único de falha (SPOF) inerentes às soluções centralizadas de proxy tradicionais, **desacoplando a administração de políticas do processamento de pacotes**.

| Componente | Responsabilidades |
| :--- | :--- |
| **Orchestrator** | Central de controle. Armazenamento de regras, definição de políticas, gerenciamento de grupos lógicos e distribuição de configurações via API REST. |
| **Sentinel** | Daemon leve executado em cada endpoint. Recebe políticas do Orchestrator, configura os filtros de kernel locais e aplica as restrições de tráfego de forma autônoma. |

### Funcionalidades Projetadas

- **Filtragem em múltiplas camadas** — as regras visam domínios (L7) e tuplas de IP/porta/protocolo (L4).
- **Políticas de lista branca / lista preta** — o modo de aplicação é definido por política e é imutável após a criação.
- **Gerenciamento de grupos lógicos** — agrupar máquinas de laboratório e aplicar políticas distintas por sala ou contexto de avaliação.
- **Modelo de posse de regras** — cada regra pertence a exatamente uma política; a exclusão de uma política remove suas regras em cascata.
- **Políticas versionadas** — um contador `version` começa em 1 e é incrementado a cada alteração aplicada, permitindo rastrear a propagação.
- **Operação autônoma dos endpoints (failover)** — o Sentinel mantém a filtragem a partir de políticas em cache caso o Orchestrator fique inacessível.
- **Baixo consumo de recursos** — projetado para imagens live efêmeras do sistema operacional, com menos de 100 MB de disco e RAM e menos de 5% de CPU.
- **Auditoria e monitoramento** — o log de requisições já está implementado; trilhas completas de auditoria administrativa estão no roadmap.

---

## Estrutura do Repositório

```
aegis/
├── cmd/orchestrator/      Ponto de entrada; inicialização do banco, servidor HTTP, encerramento gracioso
├── internal/
│   ├── api/               Camada HTTP
│   │   ├── router.go      Injeção de dependências e registro de rotas
│   │   ├── handler/       Handlers e as interfaces de serviço que eles consomem
│   │   ├── middleware/    Log de requisições
│   │   └── utils/         Codificação JSON, decodificação de payloads, mapeamento erro→status
│   ├── domain/            Entidades, validações, builders e interfaces de store (sem I/O)
│   ├── errors/            Apenas erros sentinela de pacote
│   ├── schemas/           DTOs de requisição/resposta na borda da API
│   ├── service/           Orquestração da lógica de negócio
│   ├── store/             Persistência em SQLite implementando domain.*Store
│   └── infra/
│       ├── database.go    Singleton de banco + pragmas de conexão
│       ├── migrations/    Registro e arquivos sql/
│       └── query/         Executor de queries genérico estilo ORM
├── collections/           Coleções de requisições da API no Bruno
├── docs/                  Documentação
└── Makefile               Fonte única de verdade para os comandos
```

---

## Primeiros Passos

### Dependências

- Go v1.26+
- GNU Make

### Comandos 

```bash
make init      # instala lefthook, golangci-lint, test-prettify, goimports e os hooks do Git
make tests     # executa toda a suíte de testes
make help      # lista todos os targets disponíveis
```

Executando o Orchestrator:

```bash
go run ./cmd/orchestrator
```

Ele escuta em `:8080` e inicializa o SQLite com journaling WAL, timeout de 5s para lock e chaves estrangeiras habilitadas.

> O caminho do banco (`/tmp/aegis.db`) e a porta estão atualmente fixos em `cmd/orchestrator/main.go`.

---

## Testes e Qualidade

Os testes seguem o padrão **Arrange-Act-Assert**, ficam em pacotes de teste externos ao lado dos seus alvos e seguem a convenção de nomenclatura `Test<Type>_<Method>_<Scenario>_<ExpectedResult>`. Cenários com múltiplas validações usam testes baseados em tabela (table-driven).

A cobertura tem um gate mínimo de **75%** no CI (`.github/workflows/ci.yml`); o pipeline falha abaixo desse limite. Os hooks de `pre-commit` e `pre-push` executam formatação, análise estática, `go vet` e testes.

> A variável `TEST_PACKAGES` no `Makefile` define quais pacotes são exercitados. Estenda-a quando um novo pacote ganhar testes.

---

## Contribuindo

1. Abra ou reivindique uma issue usando o template de **User Story** (pré-condições + critérios de aceitação).
2. Crie um branch com o padrão baseado em issue: `feat/issue-N-slug`.
3. Trabalhe como uma **fatia vertical** — `Store` → `Service` → `API Handler` — uma camada por vez, cada uma compilando e passando em seus próprios testes antes de subir para a próxima.
4. Garanta que `make tests` e a cobertura passem e então abra um PR referenciando a issue (`Fixes #N` / `Closes #N`).

Convenções: as entidades seguem o padrão de nomenclatura `Entity*` entre as camadas; todo símbolo exportado possui comentário de documentação; nunca faça commit automaticamente.
