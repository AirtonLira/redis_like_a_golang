# redis-like-golang

Implementação de um servidor chave-valor inspirado no Redis, desenvolvido em Go com fins educacionais. O objetivo foi aprimorar o conhecimento prático em **TCP/CLI**, **goroutines** e **mutex**, construindo do zero uma estrutura de servidor concorrente com suporte a persistência.

---

## Objetivos de Estudo

- **CLI e TCP:** Criação de um servidor que aceita conexões via protocolo TCP e interpreta comandos em texto simples (similar à interface do Redis CLI)
- **Goroutines:** Tratamento de múltiplas conexões de clientes de forma concorrente usando goroutines independentes por conexão, além de uma goroutine dedicada ao cleanup periódico de chaves expiradas
- **Mutex:** Proteção do estado compartilhado (mapa de dados em memória) utilizando `sync.RWMutex` (leituras simultâneas, escrita exclusiva) e `sync/atomic` para contadores de estatísticas thread-safe

---

## Estrutura do Projeto

```
redis_like_golang/
├── cmd/
│   └── server/
│       └── main.go                  # Ponto de entrada do servidor (em construção)
├── go.mod                           # Módulo Go (sem dependências externas)
└── internal/
    ├── adapter/
    │   └── protocol/
    │       ├── handler/
    │       │   └── tcp_handler.go   # Gerencia conexões TCP individuais
    │       └── parser.go            # Parser e formatador de comandos
    ├── domain/
    │   ├── command/
    │   │   └── command.go           # Tipos e validação de comandos
    │   ├── entity/
    │   │   └── item.go              # Entidade de dado com suporte a TTL
    │   └── repository/
    │       ├── keyvalue.go          # Interface do repositório chave-valor
    │       └── persistence.go       # Interface de persistência
    ├── infraestructure/
    │   └── storage/
    │       ├── storage.go           # Implementação em memória (thread-safe)
    │       └── persistence/
    │           ├── aof.go           # Persistência Append-Only File (AOF)
    │           └── aof_provider.go  # Factory para criação do AOF
    └── usecase/
        ├── command_handler.go       # Orquestração e execução dos comandos
        └── stats.go                 # Estatísticas do servidor (atomic)
```

---

## Arquitetura

O projeto segue os princípios de **Clean Architecture**, separando claramente as responsabilidades:

```
domain/          → Regras de negócio puras: interfaces, entidades, tipos
usecase/         → Casos de uso: orquestração entre domínio e infraestrutura
adapter/         → Adaptadores de entrada: protocolo TCP e parsing de comandos
infrastructure/  → Implementações concretas: storage em memória e persistência AOF
```

A dependência flui sempre para dentro (em direção ao domínio), sem que camadas internas conheçam as externas.

---

## Funcionalidades Implementadas

### Comandos Suportados

| Comando | Tipo | Descrição |
|---------|------|-----------|
| `SET key value` | Escrita | Armazena um valor para uma chave |
| `GET key` | Leitura | Retorna o valor de uma chave |
| `DEL key [key ...]` | Escrita | Remove uma ou mais chaves |
| `EXPIRE key seconds` | Escrita | Define tempo de expiração (TTL) em segundos |
| `TTL key` | Leitura | Retorna o TTL restante da chave |
| `PERSIST key` | Escrita | Remove a expiração de uma chave |
| `KEYS pattern` | Leitura | Lista chaves que correspondem ao padrão |
| `EXISTS key [key ...]` | Leitura | Verifica se uma ou mais chaves existem |
| `PING [message]` | Controle | Health check — retorna PONG |
| `INFO [section]` | Leitura | Exibe estatísticas do servidor |
| `QUIT` | Controle | Encerra a conexão do cliente |

### Storage em Memória (`storage.go`)

- Mapa `map[string]*entity.Item` protegido por `sync.RWMutex`
- Leituras concorrentes com `RLock` e escrita exclusiva com `Lock`
- Cleanup automático de chaves expiradas via goroutine com ticker configurável
- Busca de padrão de chaves via `filepath.Match`
- Retornos padronizados de TTL: `-2` (não existe), `-1` (sem expiração), `n` (segundos restantes)

### Persistência AOF (`aof.go`)

- Cada comando de escrita é gravado em arquivo de texto linha a linha
- `fsync` após cada escrita garante durabilidade em caso de crash
- Mutex exclusivo para escrita no arquivo
- **Replay** ao reiniciar: o arquivo AOF é lido e os comandos são reaplicados no store para restaurar o estado
- Comandos persistidos: `SET`, `DEL`, `EXPIRE`, `PERSIST`

### Conexões TCP (`tcp_handler.go`)

- Cada conexão aceita é tratada em uma goroutine separada
- Timeout de 5 minutos por conexão via `context.WithTimeout`
- Leitura linha a linha com `bufio.Scanner`
- Verificação de cancelamento de contexto a cada iteração

### Estatísticas (`stats.go`)

- Contadores atômicos com `sync/atomic` para total de comandos e conexões
- Uptime calculado desde a inicialização
- Output no formato INFO inspirado no Redis

---

## Tecnologias e Conceitos

| Conceito | Onde foi aplicado |
|----------|-------------------|
| **Goroutines** | Conexões TCP concorrentes, cleanup periódico de TTL |
| **sync.RWMutex** | Proteção do mapa de dados no storage |
| **sync/atomic** | Contadores de comandos e conexões em Stats |
| **Channels** | Sinal de parada do cleanup (`stopCleanup chan struct{}`) |
| **context.Context** | Timeout por conexão, cancelamento propagado |
| **Interfaces** | `KeyValueRepository` e `PersistenceRepository` para desacoplamento |
| **Clean Architecture** | Separação entre domain, usecase, adapter e infrastructure |
| **AOF** | Persistência durável inspirada na estratégia do Redis |

---

## Status do Projeto

| Componente | Status |
|------------|--------|
| Camada de domínio | Completo |
| Storage em memória | Completo |
| Persistência AOF | Completo |
| Parser de comandos | Completo |
| Handler TCP | Completo |
| CommandHandler (11 comandos) | Completo |
| Estatísticas do servidor | Completo |
| Ponto de entrada (`main.go`) | Em construção |

> O servidor ainda não possui o `main.go` finalizado para inicialização, configuração de porta e flags de linha de comando.

---

## Como Conectar (quando main.go estiver pronto)

```bash
# Conectar via telnet ou netcat
telnet localhost 6379
nc localhost 6379

# Exemplos de comandos
SET nome "Go Developer"
GET nome
EXPIRE nome 60
TTL nome
KEYS *
INFO
PING
QUIT
```

---

## Requisitos

- Go 1.22.2 ou superior
- Sem dependências externas (apenas stdlib)

---

*Projeto desenvolvido com objetivo de aprimorar estudos em Go, com foco em concorrência (goroutines e mutex), protocolos TCP e persistência de dados.*
