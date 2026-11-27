# Arquitetura — Kurio NFT Marketplace

Este documento apresenta a arquitetura técnica, os contratos REST, as estratégias de gerenciamento de estado, os mecanismos de mocking e as limitações conhecidas do Kurio NFT Marketplace.

---

## 1. Visão geral

A aplicação utiliza uma arquitetura baseada em componentes React, com separação entre interface, gerenciamento de estado, acesso à API, regras de simulação e roteamento.

### Principais tecnologias

- **React 19 e TypeScript 7:** construção da interface e tipagem.
- **TanStack Router:** roteamento da aplicação.
- **TanStack Query:** gerenciamento de estado remoto e cache.
- **Axios:** comunicação HTTP e interceptors.
- **MSW 2:** interceptação e simulação de API.
- **Socket.IO Client:** estrutura de comunicação por eventos.
- **Tailwind CSS 4:** estilização.
- **Vite 8:** desenvolvimento e build.
- **Zod:** biblioteca de validação de esquemas, presente nas dependências.
- **Playwright:** ferramenta de testes End-to-End.

---

## 2. Contratos REST

Base URL: `/api`.

As requisições são interceptadas pelo MSW quando o mocking está habilitado.

### Sessão e conta

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/auth/register` | Cria uma conta. Recebe `name`, `email` e `password`. |
| POST | `/auth/login` | Autentica o usuário. Recebe `email` e `password`. |
| GET | `/auth/session` | Consulta a sessão utilizando o token de autenticação. |
| DELETE | `/auth/session` | Encerra a sessão. |

Os mocks incluem respostas de erro como conflito de cadastro (409) e credenciais inválidas (401).

### NFTs

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/nfts` | Lista NFTs com filtros, ordenação e paginação. |
| GET | `/nfts/:id` | Recupera os detalhes de um NFT. |

Parâmetros de listagem implementados:

- `q`
- `category`
- `network`
- `minPrice`
- `maxPrice`
- `sort`
- `page`
- `limit`

As opções de ordenação incluem recentes, menor preço, maior preço e popularidade.

### Favoritos

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/favorites` | Lista os favoritos do usuário autenticado. |
| POST | `/favorites` | Adiciona um NFT aos favoritos. |
| DELETE | `/favorites/:nftId` | Remove um NFT dos favoritos. |

As operações exigem autenticação. A tentativa de adicionar um favorito já existente retorna conflito (409).

### Carrinho

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/cart` | Recupera o carrinho do usuário ou visitante. |
| POST | `/cart/items` | Adiciona um item ao carrinho. |
| PATCH | `/cart/items/:nftId/:editionId` | Atualiza a quantidade de um item. |
| DELETE | `/cart/items/:nftId/:editionId` | Remove um item do carrinho. |

O carrinho de visitantes é identificado separadamente do carrinho dos usuários autenticados.

Os handlers validam a existência do NFT e da edição, além da quantidade e disponibilidade. O processo de autenticação pode mesclar o carrinho do visitante ao carrinho do usuário.

### Cotação

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/quote` | Valida itens, preços, disponibilidade e cupons, retornando os dados da cotação. |

A resposta pode incluir indicadores de alteração de preço e disponibilidade, subtotal, desconto, taxa de rede, total e prazo de validade da cotação.

Cupons disponíveis nos mocks:

- `KURIO10`: desconto de 10%.
- `GENESIS20`: desconto de 20%.

A cotação simulada possui validade de cinco minutos. O cálculo da taxa de rede utiliza a rede do primeiro item da cotação, como simplificação do ambiente de demonstração.

**Limitação:** a comparação de preço implementada no handler consulta o carrinho de visitante (`guest`), inclusive quando existe usuário autenticado. Esse comportamento pertence à implementação mock e não representa uma validação completa de backend de produção.

### Pedidos

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/orders` | Cria um pedido. |
| GET | `/orders` | Lista pedidos do usuário autenticado. |
| GET | `/orders/:id` | Recupera os detalhes de um pedido pelo identificador. |

A criação de pedidos utiliza o campo `idempotencyKey`.

Os pedidos são inicialmente registrados com status `pending`. O handler simula o processamento do pagamento e atualiza o status para `confirmed` ou `refused`, podendo gerar um `txHash`.

O resultado é simulado após um intervalo de aproximadamente 2,5 segundos, com sucesso ou recusa determinados aleatoriamente.

**Limitação:** o endpoint de consulta individual exige autenticação, mas o handler analisado não verifica se o pedido solicitado pertence ao usuário autenticado.

### Perfil e carteiras

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/profile` | Recupera os dados do perfil. |
| PATCH | `/profile` | Atualiza dados do perfil. |
| POST | `/profile/password` | Altera a senha. |
| GET | `/wallets` | Lista carteiras do usuário. |
| PUT | `/wallets` | Cria ou atualiza uma carteira. |

Essas operações exigem autenticação por token de sessão.

---

## 3. Política de sessão

O gerenciamento de sessão utiliza um token armazenado no `localStorage`, sob a chave `session_token`.

Principais responsabilidades:

- O Axios adiciona o token de autenticação às requisições.
- Respostas HTTP 401 disparam o evento global `session:expired`.
- O mecanismo de sessão da aplicação pode utilizar esse evento para tratar a expiração e redirecionar o usuário.
- O logout remove o token e limpa dados privados do cache do TanStack Query.
- A troca de usuário deve preservar o isolamento dos dados privados.

O processo de cadastro ou login cria uma sessão simulada e registra um timestamp de validade de 24 horas.

**Limitação:** nos handlers analisados, o timestamp de validade é registrado, mas não existe uma verificação automática desse prazo antes de aceitar a sessão. A expiração real após 24 horas não está implementada nesses handlers.

O carrinho de visitante pode ser mesclado ao carrinho do usuário