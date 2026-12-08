# software-architecture-practice

![Lastro: plataforma de trading de BTC com microsserviços](docs/sdd/imagens/lastro-capa.png)

O Lastro é uma plataforma experimental de negociação de ativos digitais, com BTC-USD como mercado de exemplo. O projeto parte de um desafio do curso de Arquitetura de Software do Rodrigo Branas e usa microsserviços para estudar limites de domínio, coordenação de transações e consistência eventual.

A plataforma permite cadastrar contas, depositar e sacar saldo de demonstração, enviar e cancelar ordens limitadas e consultar o livro de ofertas e o histórico de negociações. Este repositório reúne a especificação, a infraestrutura compartilhada e os comandos para executar os cinco serviços de backend e o cliente web.

## Demonstração do Lastro

O tour abaixo mostra o livro de ofertas, o preenchimento da boleta pelo preço selecionado, a carteira e o histórico de ordens. [Abrir o tour em tamanho original](docs/sdd/imagens/lastro-tour.gif).

O cliente web reúne livro de ofertas, profundidade, formulário de ordem, carteira e histórico de ordens. A interface inclui layouts para desktop e celular e ajuda contextual para termos de negociação.

![Tour pelo app: livro de ofertas, clique no preço preenchendo o formulário de ordem, carteira e ordens](docs/sdd/imagens/lastro-tour.gif)

| Mercado | Carteira |
|---|---|
| ![Mercado: último preço, livro de ofertas com acumulado, profundidade, negociações e formulário de ordem](docs/sdd/imagens/mercado.png) | ![Carteira: patrimônio estimado, saldos disponível e em ordens, depósito e saque](docs/sdd/imagens/carteira.png) |
| **Ordens** | **Detalhe da ordem** |
| ![Ordens: filtros com contagem, execução por linha e cancelamento](docs/sdd/imagens/ordens.png) | ![Detalhe: andamento, execução e resumo da ordem](docs/sdd/imagens/detalhe.png) |

| Entrar | Celular: mercado | Celular: ordem |
|---|---|---|
| ![Tela de entrada com livro de ofertas ao vivo](docs/sdd/imagens/entrar.png) | ![Mercado no celular, com abas](docs/sdd/imagens/celular-mercado.png) | ![Formulário de ordem no celular](docs/sdd/imagens/celular-ordem.png) |

As imagens são geradas com `make readme-media` no repositório do front.

## Arquitetura

| Serviço | O que faz | Repositório |
|---|---|---|
| `account` | Cadastro e consulta da conta, com saldos projetados | [software-architecture-practice-account](https://github.com/erichenriquesm/software-architecture-practice-account) |
| `wallet` | Depósito, saque, reserva de saldo e liquidação | [software-architecture-practice-wallet](https://github.com/erichenriquesm/software-architecture-practice-wallet) |
| `order` | Ordens limitadas, cancelamento e histórico | [software-architecture-practice-order](https://github.com/erichenriquesm/software-architecture-practice-order) |
| `matching` | Mantém o livro de ofertas e registra negociações por prioridade de preço e tempo | [software-architecture-practice-matching](https://github.com/erichenriquesm/software-architecture-practice-matching) |
| `market-data` | Profundidade, negociações e estatísticas de 24 h | [software-architecture-practice-market-data](https://github.com/erichenriquesm/software-architecture-practice-market-data) |
| `frontend` | Cliente web: Vue 3, Pinia, composables e o design system Lastro | [software-architecture-practice-frontend](https://github.com/erichenriquesm/software-architecture-practice-frontend) |

O backend usa Node.js, TypeScript, Fastify e PostgreSQL com Kysely. Cada serviço tem seu próprio banco. O RabbitMQ transporta eventos entre os contextos, o Redis apoia o controle de taxa e o nginx concentra o acesso HTTP. O cliente usa Vue 3, Pinia e TanStack Vue Query. Há chamadas gRPC internas do `wallet` ao `account` para consultar a existência da conta. [Mapa de contextos](docs/sdd/02-design-estrategico.md) · [Princípios de arquitetura](docs/sdd/01-principios.md)

[Registros de decisões arquiteturais](docs/adr/)

### Da ordem à liquidação

As mensagens entre serviços no diagrama passam pelo RabbitMQ. O fluxo começa com uma ordem em `pending`, e a ordem só é encaminhada ao motor de matching após a confirmação da reserva.

```mermaid
sequenceDiagram
    participant O as order
    participant W as wallet
    participant M as matching
    participant D as market-data
    Note over O: Registra a ordem em pending
    O--)W: order.placed
    alt Saldo reservado
        W--)O: wallet.fundsReserved
        Note over O: Muda a ordem para open
        O--)M: order.accepted
        opt Ofertas compatíveis
            M--)W: matching.tradeExecuted
            M--)O: matching.tradeExecuted
            M--)D: matching.tradeExecuted
        end
        M--)D: matching.bookSnapshot
    else Reserva rejeitada
        W--)O: wallet.fundsReservationRejected
        Note over O: Muda a ordem para rejected
    end
```

O `wallet` valida o saldo antes de reservar fundos e registra movimentações no ledger. O `matching` aplica prioridade por preço e tempo, registra cada negociação e publica os eventos consumidos pelo `wallet` para liquidação e pelo `order` para registrar as execuções. Ordens pendentes anuladas por cancelamento ou expiração têm um fluxo de compensação para a reserva. [Sagas de ordem, liquidação e cancelamento](docs/sdd/06-sagas.md)

### Trade-offs e limites

- **Transações por serviço.** O outbox grava a mudança de estado e o evento na mesma transação local nos fluxos que publicam eventos. O inbox registra as mensagens processadas para evitar reaplicar uma entrega. Essa separação permite retomar etapas por mensagem, com estados intermediários visíveis enquanto a saga avança. [Outbox, inbox e retries](docs/sdd/03-mensageria.md)
- **Leituras por projeção.** O `account` consulta uma projeção de saldos mantida a partir de eventos do `wallet`. O `market-data` mantém projeções de negociações e snapshots do livro. Essas leituras podem ficar defasadas enquanto os eventos são processados. O rebuild de mercado parte de negociações e snapshots republicados pelo `matching`. [Reconstrução de projeções](docs/sdd/03-mensageria.md#8-rebuild-de-projeções-republish-a-partir-do-produtor)
- **Escopo de estudo.** O fluxo de negociação cobre ordens limitadas. Ordens a mercado ficam fora do escopo. O Compose fornece o ambiente local, e a especificação trata a implantação em nuvem como referência. [Decisões de produto](docs/sdd/10-decisoes.md#q8) · [Ambiente Docker](docs/sdd/04-ambiente-docker.md)

## Execução local

A execução local requer Git, `make` e Docker em execução com o plugin Docker Compose v2.

```bash
git clone https://github.com/erichenriquesm/software-architecture-practice.git
cd software-architecture-practice
make clone   # clona os cinco serviços em backend/<serviço>/ e o front em frontend/
make up      # cria os .env, sobe infra + serviços, roda as migrações e sobe o front
```

O app abre em `http://localhost:5173`, a API atende em `http://127.0.0.1:8080` pelo edge e o painel local do RabbitMQ fica em `http://127.0.0.1:15672` (`admin` / `admin-rabbitmq-dev`).

| Comando (na raiz) | O que faz |
|---|---|
| `make clone` · `make pull` | clona os serviços e o front que faltam · atualiza todos |
| `make up` · `make down` · `make ps` · `make logs` | sobe, derruba, lista e acompanha backend e front juntos |

## Testes

Após `make clone`, os comandos abaixo são executados na raiz. Todos usam Docker.

| Comando | Validação |
|---|---|
| `make test` | Verificações estáticas e testes de unidade e integração dos serviços, contratos e layout, além das verificações estáticas e testes de unidade e componentes do frontend. Usa contêineres de teste sem iniciar a plataforma completa. |
| `make e2e` | Sobe a plataforma e executa testes HTTP pelo edge e testes do cliente com Playwright. O E2E do backend cobre, entre outros casos, cruzamento de ordens e liquidação, rejeição por saldo insuficiente e liberação de reserva no cancelamento. |
| `make check` | Compara as cópias dos contratos com os originais e verifica o layout da raiz. |

[Estratégia de testes](docs/sdd/05-estrategia-de-testes.md) · [Cenários E2E pelo edge](backend/e2e/test/platform.test.ts)

## O que tem aqui

| Pasta | Conteúdo |
|---|---|
| [`docs/sdd/`](docs/sdd/README.md) | A especificação: princípios, design estratégico, mensageria, ambiente, testes, sagas, rate limiting, autenticação e a spec de cada serviço |
| `backend/infra/` | RabbitMQ, Redis e o edge (nginx), mais os contratos sem dono (envelope e catálogo de mercados) |
| `backend/scripts/` | `check-schemas.ts` |
| `Makefile`, `repos.txt` | Os comandos de tudo (chamam os `Makefile` de `backend/` e `frontend/`) e a lista dos repositórios |
| `backend/Makefile`, `backend/docker-compose.yml` | Comandos só do backend (migrações, infra, rebuild das projeções) e o compose da plataforma |
