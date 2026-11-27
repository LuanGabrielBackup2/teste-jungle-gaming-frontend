# Kurio — NFT Marketplace

Marketplace de NFTs desenvolvido como desafio técnico Frontend da Jungle Gaming, utilizando React, TypeScript, TanStack Router, TanStack Query, Axios, MSW e Socket.IO Client.

A aplicação apresenta fluxos de autenticação, catálogo de NFTs, favoritos, carrinho, checkout, pedidos, perfil e gerenciamento de carteiras, com dados simulados para demonstração.

## Links do projeto

- **Repositório GitHub:** [teste-jungle-gaming-frontend](https://github.com/LuanGabrielBackup2/teste-jungle-gaming-frontend)
- **Demonstração online (Vercel):** [Acessar Kurio NFT Marketplace](https://teste-jungle-gaming-frontend-one.vercel.app/)

---

## 1. Tecnologias utilizadas

| Responsabilidade | Tecnologia |
|---|---|
| Interface | React 19 |
| Linguagem | TypeScript 7 |
| Roteamento | TanStack Router |
| Estado remoto | TanStack Query |
| Cliente HTTP | Axios |
| Estilização | Tailwind CSS 4 |
| Mocking de API | MSW 2 |
| Comunicação por eventos | Socket.IO Client |
| Validação de esquemas | Zod |
| Testes E2E | Playwright |
| Build | Vite 8 |

## 2. Pré-requisitos

- Node.js 20.19+ ou 22.12+.
- npm 9 ou superior.

## 3. Instalação

Clone o repositório:

```bash
git clone https://github.com/LuanGabrielBackup2/teste-jungle-gaming-frontend.git
cd teste-jungle-gaming-frontend
```

Instale as dependências:

```bash
npm install
```

Inicialize o Service Worker do MSW:

```bash
npm run mock:init
```

Inicie a aplicação:

```bash
npm run dev
```

A aplicação estará disponível em:

[http://localhost:5173](http://localhost:5173)

## 4. Variáveis de ambiente

A aplicação utiliza a variável `VITE_MOCK` para controlar a inicialização do ambiente de mocking.

| Configuração | Valor | Comportamento |
|---|---|---|
| `VITE_MOCK=true` | Ativado | Inicializa o MSW e os mocks da aplicação. |
| `VITE_MOCK=false` | Desativado | Não inicializa o MSW. |

Para desenvolvimento local com dados simulados, utilize:

```env
VITE_MOCK=true
```

Para disponibilizar a demonstração online com os mocks, configure a variável:

```env
VITE_MOCK=true
```

Essa configuração deve ser aplicada ao ambiente Production da Vercel antes de gerar um novo deploy.

**Importante:** as variáveis `VITE_*` são utilizadas durante o processo de build. Após alterar a configuração na Vercel, é necessário gerar um novo deploy para aplicar a mudança.

Quando `VITE_MOCK` não está definido como `true`, o MSW não é inicializado. Nesse cenário, as requisições dependem de uma API real compatível com os endpoints utilizados pela aplicação.

## 5. Comandos disponíveis

```bash
# Desenvolvimento
npm run dev

# Build de produção
npm run build

# Visualização do build
npm run preview

# Verificação de tipos
npm run typecheck

# Análise estática
npm run lint

# Testes E2E com Playwright
npm run test:e2e

# Interface visual do Playwright
npm run test:e2e:ui

# Inicialização do Service Worker do MSW
npm run mock:init
```

### Validação técnica

Durante a validação do projeto foram registrados:

- Build de produção executado com sucesso.
- Verificação de tipos TypeScript executada com sucesso.
- 46 de 46 testes Playwright aprovados na execução registrada.

## 6. Credenciais fictícias

Dois usuários estão disponíveis nos mocks para testar os fluxos da aplicação.

| Usuário | E-mail | Senha |
|---|---|---|
| Alice Collector | `alice@kurio.dev` | `alice123` |
| Bob NFTer | `bob@kurio.dev` | `bob123` |

Essas credenciais são exclusivamente demonstrativas e não devem ser utilizadas em serviços reais.

## 7. Dados simulados e cenários

As respostas da API são simuladas utilizando MSW. O banco de dados mock utiliza persistência no `localStorage`.

### Reset dos dados

Para restaurar os dados iniciais, abra o console do navegador e execute:

```javascript
localStorage.removeItem("kurio_mock_db");
location.reload();
```

### Cenários disponíveis

| Cenário | Como reproduzir |
|---|---|
| Fluxo de compra | Catálogo → detalhe → carrinho → checkout |
| Resultado vazio | Pesquisar por `xyzabc` |
| NFT inexistente | Acessar `/nft/nft-999` |
| Sessão expirada | Remover `session_token` do localStorage e acessar `/profile` |
| Cadastro duplicado | Tentar cadastrar `alice@kurio.dev` |
| Cupom inválido | Utilizar um código diferente dos cupons disponíveis |
| Cupom válido | Utilizar `KURIO10` ou `GENESIS20` |
| Pagamento | Finalizar um checkout e observar o resultado simulado |
| Erro de senha | Informar uma senha atual incorreta na alteração de senha do perfil |

### Cupons disponíveis

- `KURIO10`: desconto de 10%.
- `GENESIS20`: desconto de 20%.

## 8. Fluxos principais

### Compra completa

1. Acesse a página inicial.
2. Selecione um NFT no catálogo.
3. Escolha uma edição e quantidade.
4. Adicione o NFT ao carrinho.
5. Acesse o carrinho.
6. Opcionalmente, aplique um cupom.
7. Avance para o pagamento.
8. Faça login, caso necessário.
9. Revise o pedido e selecione a carteira.
10. Confirme a compra e acompanhe o resultado da simulação.

### Favoritos

1. Faça login.
2. Acesse o catálogo.
3. Clique no ícone de favorito de um NFT.
4. Consulte os favoritos posteriormente.

### Troca de usuário

1. Faça logout.
2. Entre com outra conta fictícia.
3. Verifique os dados de carrinho, favoritos e pedidos de cada usuário.

## 9. Estrutura do projeto

```text
src/
├── components/
│   ├── auth/
│   ├── cart/
│   ├── checkout/
│   ├── layout/
│   ├── nft/
│   ├── profile/
│   └── shared/
├── hooks/
├── lib/
├── mocks/
│   ├── fixtures/
│   └── handlers/
├── routes/
└── types/
```

### Principais responsabilidades

- `components/`: componentes e páginas da aplicação.
- `hooks/`: gerenciamento de dados, autenticação, carrinho e operações relacionadas.
- `lib/`: configuração HTTP, cache, utilitários e gerenciamento de sessão.
- `mocks/`: banco simulado, fixtures e handlers da API.
- `routes/`: definição das rotas com TanStack Router.
- `types/`: contratos e tipagens TypeScript.

Para mais detalhes sobre contratos REST, estratégias de cache e decisões técnicas, consulte [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## 10. Comunicação em tempo real

O projeto possui dependência do Socket.IO Client e módulos próprios para organizar a conexão e os eventos.

A implementação atual utiliza uma simulação local em `src/mocks/socket.ts`:

- `nft.updated`: simula alterações de preços e atualiza o banco mock.
- `order.updated`: possui uma rotina de verificação de pedidos pendentes, com limitações na detecção das mudanças de status.

**Limitação:** não há servidor Socket.IO real nem comunicação de eventos pela rede. A integração completa com um servidor e a emissão confiável de atualizações de pedidos permanecem pendentes.

## 11. Implantação na Vercel

A aplicação está disponibilizada online pela Vercel:

**[https://teste-jungle-gaming-frontend-one.vercel.app/](https://teste-jungle-gaming-frontend-one.vercel.app/)**

### Configuração do projeto

| Configuração | Valor |
|---|---|
| Plataforma | Vercel |
| Framework | Vite |
| Comando de instalação | `npm install` |
| Comando de build | `npm run build` |
| Diretório de saída | `dist` |
| Variável para demonstração com mocks | `VITE_MOCK=true` |

### Como configurar ou atualizar o deploy

1. Acesse [Vercel Dashboard](https://vercel.com/dashboard).
2. Abra o projeto correspondente ao repositório `teste-jungle-gaming-frontend`.
3. Acesse **Settings → Environment Variables**.
4. Configure `VITE_MOCK` com o valor `true` no ambiente Production.
5. Salve a configuração.
6. Acesse a seção **Deployments**.
7. Gere um novo deploy para aplicar as alterações.

O projeto utiliza integração com GitHub para disponibilizar deployments a partir do repositório conectado, conforme a configuração da Vercel.

### Configuração de rotas SPA

O arquivo `vercel.json` contém a configuração de rewrite para direcionar as rotas da aplicação ao `index.html`, permitindo a navegação direta pelas páginas do marketplace.

## 12. Observações sobre a implementação

- A API é simulada pelo MSW.
- Os dados do ambiente de demonstração são persistidos no `localStorage`.
- A autenticação não representa um sistema de segurança de produção.
- O Socket.IO utiliza simulação local, sem servidor real.
- A biblioteca shadcn/ui não foi integrada ao projeto.
- A implementação visual foi desenvolvida com React, CSS e Tailwind CSS.

Para informações técnicas detalhadas, incluindo limitações conhecidas e contratos REST, consulte [`ARCHITECTURE.md`](./ARCHITECTURE.md).

---

**Kurio — NFT Marketplace**

Projeto desenvolvido como desafio técnico Frontend da Jungle Gaming.