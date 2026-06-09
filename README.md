# whatdash
Real profit tracking for live sellers
# WhatDash — Documento Técnico Completo

## Para o desenvolvedor executar com Claude Code

-----

## 1. O PRODUTO

WhatDash é um SaaS para live sellers do Whatnot, TikTok Shop e Amazon Live.

**Diferencial único:** Mostra o lucro real após custo do produto em tempo real durante as lives. Nenhuma plataforma faz isso hoje.

**Validação:** 11 pessoas na lista de espera, 6 emails coletados em 24 horas de posts orgânicos no Facebook.

-----

## 2. STACK

- **Frontend:** Next.js 14 (App Router)
- **Backend/DB:** Supabase (auth + database + realtime)
- **Estilo:** Tailwind CSS
- **AI:** Claude API (Anthropic)
- **Deploy:** Vercel
- **Pagamentos:** Stripe

-----

## 3. INSTALAR CLAUDE CODE NO WINDOWS

```bash
# 1. Instalar Node.js (https://nodejs.org) — versão LTS
# 2. Abrir PowerShell como administrador e rodar:
npm install -g @anthropic-ai/claude-code

# 3. Autenticar:
claude

# 4. Seguir as instruções de login
```

-----

## 4. CRIAR O PROJETO

```bash
# No PowerShell:
npx create-next-app@latest whatdash --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"

cd whatdash

# Instalar dependências
npm install @supabase/supabase-js @supabase/auth-helpers-nextjs
npm install lucide-react
npm install stripe @stripe/stripe-js

# Abrir Claude Code dentro da pasta
claude
```

-----

## 5. BANCO DE DADOS — SUPABASE

Criar conta em supabase.com e executar esse SQL no editor:

```sql
-- USUÁRIOS (gerenciado pelo Supabase Auth)

-- PRODUTOS/INVENTÁRIO
create table products (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade,
  name text not null,
  sku text,
  category text,
  cost_price decimal(10,2) not null,
  sale_price decimal(10,2) not null,
  stock integer default 0,
  emoji text default '📦',
  created_at timestamp with time zone default now()
);

-- LIVES/SESSÕES
create table live_sessions (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade,
  platform text check (platform in ('whatnot', 'tiktok_shop', 'amazon_live')),
  started_at timestamp with time zone default now(),
  ended_at timestamp with time zone,
  total_revenue decimal(10,2) default 0,
  total_cost decimal(10,2) default 0,
  total_profit decimal(10,2) default 0,
  total_sales integer default 0,
  status text default 'active' check (status in ('active', 'ended'))
);

-- VENDAS (dentro de uma live)
create table sales (
  id uuid default gen_random_uuid() primary key,
  session_id uuid references live_sessions(id) on delete cascade,
  user_id uuid references auth.users(id) on delete cascade,
  product_id uuid references products(id),
  product_name text not null,
  cost_price decimal(10,2) not null,
  sale_price decimal(10,2) not null,
  quantity integer default 1,
  profit decimal(10,2) not null,
  created_at timestamp with time zone default now()
);

-- ROW LEVEL SECURITY
alter table products enable row level security;
alter table live_sessions enable row level security;
alter table sales enable row level security;

create policy "Users can manage own products" on products
  for all using (auth.uid() = user_id);

create policy "Users can manage own sessions" on live_sessions
  for all using (auth.uid() = user_id);

create policy "Users can manage own sales" on sales
  for all using (auth.uid() = user_id);
```

-----

## 6. VARIÁVEIS DE AMBIENTE

Criar arquivo `.env.local` na raiz do projeto:

```env
NEXT_PUBLIC_SUPABASE_URL=sua_url_do_supabase
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua_chave_anon
SUPABASE_SERVICE_ROLE_KEY=sua_service_role_key
ANTHROPIC_API_KEY=sua_chave_anthropic
STRIPE_SECRET_KEY=sua_chave_stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=sua_chave_publica_stripe
```

-----

## 7. ESTRUTURA DE PASTAS

```
whatdash/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx
│   │   │   └── signup/page.tsx
│   │   ├── (dashboard)/
│   │   │   ├── overview/page.tsx
│   │   │   ├── inventory/page.tsx
│   │   │   └── live/page.tsx
│   │   ├── layout.tsx
│   │   └── page.tsx (landing page)
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Sidebar.tsx
│   │   │   └── Topbar.tsx
│   │   ├── inventory/
│   │   │   ├── ProductTable.tsx
│   │   │   └── AddProductModal.tsx
│   │   ├── live/
│   │   │   ├── LiveTracker.tsx
│   │   │   ├── SalesFeed.tsx
│   │   │   ├── ProfitPanel.tsx
│   │   │   └── AddSaleForm.tsx
│   │   └── overview/
│   │       ├── StatsRow.tsx
│   │       └── RecentLives.tsx
│   ├── lib/
│   │   ├── supabase/
│   │   │   ├── client.ts
│   │   │   └── server.ts
│   │   └── utils.ts
│   └── types/
│       └── index.ts
```

-----

## 8. AS 3 TELAS — DESCRIÇÃO COMPLETA

### TELA 1 — OVERVIEW

- 4 stat cards: Net Profit, Total Revenue, Avg Margin, Lives This Month
- Breakdown por plataforma (Whatnot, TikTok Shop, Amazon Live)
- Gráfico de barras: Revenue vs Profit por live
- Top 5 produtos por lucro
- Histórico das últimas lives com lucro/margem

### TELA 2 — INVENTORY

- Tabela com: nome, SKU, categoria, stock, custo, preço de venda, margem (barra visual), lucro real por unidade
- Botão “Add Product” abre modal
- Busca em tempo real
- Filtro por categoria
- Export CSV

**Modal Add Product campos:**

- Product Name
- SKU
- Category
- Cost Price ($)
- Sale Price ($)
- Stock
- Emoji (opcional)

### TELA 3 — LIVE TRACKER

- Botão “Start Live” → abre sessão no banco
- Timer de duração da live
- Seletor de plataforma (Whatnot / TikTok Shop / Amazon Live)
- **Painel de lucro real** (número grande verde) atualizado a cada venda
- Stats: Revenue, Cost, Sales, Margin
- Feed de vendas em tempo real (mais recente no topo)
- Formulário “Register Sale”: selecionar produto do inventário, preço final, quantidade → calcula e salva profit automaticamente
- Botão “End Live” → fecha sessão, salva resumo no banco

-----

## 9. DESIGN

**Cores:**

- Background: #0a0a0a
- Surface: #111111
- Border: #222222
- Texto: #f0f0f0
- Verde (profit): #00e676
- Vermelho (cost): #ff4444
- Azul (revenue): #4fc3f7
- Amarelo (margin): #ffd600

**Fontes:**

- Syne (títulos e números grandes) — Google Fonts
- DM Sans (texto geral)
- DM Mono (valores monetários e código)

**Estilo geral:**

- Dark theme
- Sidebar fixa 220px colapsável
- Bordas sutis #222
- Cards com borda superior colorida (accent)
- Sem sombras pesadas
- Animações suaves (0.15s-0.25s)

-----

## 10. PROMPT PARA COLAR NO CLAUDE CODE

Cole esse prompt no Claude Code para começar:

```
Build WhatDash, a SaaS dashboard for live sellers on Whatnot, TikTok Shop and Amazon Live.

The core value: show REAL profit after product cost in real time during lives. No platform does this today.

Stack: Next.js 14 App Router, Supabase, Tailwind CSS, TypeScript.

Design: dark theme (#0a0a0a background), green (#00e676) for profit, red (#ff4444) for cost, fonts: Syne for headings, DM Mono for numbers.

Build these 3 pages:

1. INVENTORY PAGE
- Table showing: product name, SKU, category, stock badge, cost price, sale price, margin bar, real profit per unit
- Add Product modal with fields: name, sku, category, cost_price, sale_price, stock
- Real-time search filter
- All data from Supabase products table

2. LIVE TRACKER PAGE  
- Start Live button that creates a live_session in Supabase
- Live timer counting up
- Platform selector (Whatnot / TikTok Shop / Amazon Live)
- Big green profit number updated in real time on each sale
- Stats: Revenue, Cost, Sales count, Margin %
- Sales feed (newest first) showing product, cost, sale price, profit per item
- Register Sale form: select product from inventory dropdown, enter final price, quantity → auto-calculate profit → save to sales table → update session totals
- End Live button that closes the session

3. OVERVIEW PAGE
- 4 stat cards: Net Profit (green), Total Revenue, Avg Margin, Total Lives
- Platform breakdown: profit by Whatnot / TikTok Shop / Amazon Live
- Bar chart: Revenue vs Profit for last 7 lives
- Top 5 products by profit
- Recent lives list with platform, duration, sales count, profit, margin

Include Supabase auth (login/signup pages).
Include collapsible sidebar with navigation.
Use Row Level Security so users only see their own data.

Start with the Supabase client setup, then build the Inventory page first.
```

-----

## 11. ORDEM DE BUILD

1. Setup Supabase (criar tabelas com o SQL acima)
1. Configurar .env.local
1. Criar projeto Next.js
1. Setup Supabase client
1. Auth (login/signup)
1. Layout (sidebar + topbar)
1. **Inventory page** — mais simples, testa o banco
1. **Live Tracker page** — coração do produto
1. **Overview page** — dados agregados
1. Deploy na Vercel

-----

## 12. STRIPE — INTEGRAÇÃO COMPLETA

### Criar conta

1. Vai em stripe.com e cria conta
1. Pega as chaves em **Developers → API Keys**
1. Coloca no `.env.local`:

```env
STRIPE_SECRET_KEY=sk_live_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

### Criar produto no Stripe

1. No dashboard do Stripe vai em **Products → Add Product**
1. Nome: **WhatDash Pro**
1. Preço: **$29/mês** (recurring)
1. Copia o **Price ID** — vai usar no código

### SQL adicional no Supabase

```sql
-- SUBSCRIPTIONS
create table subscriptions (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade unique,
  stripe_customer_id text,
  stripe_subscription_id text,
  status text default 'trialing',
  trial_ends_at timestamp with time zone,
  current_period_end timestamp with time zone,
  created_at timestamp with time zone default now()
);

alter table subscriptions enable row level security;

create policy "Users can view own subscription" on subscriptions
  for select using (auth.uid() = user_id);
```

### Fluxo de pagamento

1. Usuário se cadastra → entra em trial de 15 dias automaticamente
1. No dia 15 → Stripe cobra $29/mês automaticamente
1. Se não pagar → acesso bloqueado

### Arquivos a criar

```
src/app/api/
├── stripe/
│   ├── checkout/route.ts      ← cria sessão de pagamento
│   ├── webhook/route.ts       ← recebe eventos do Stripe
│   └── portal/route.ts        ← portal de gerenciamento
```

### Prompt para Claude Code implementar Stripe

```
Add Stripe subscription to WhatDash:

1. When user signs up, create Stripe customer and start 15-day free trial
2. After trial, charge $29/month automatically  
3. Create /api/stripe/checkout route that creates a Stripe checkout session
4. Create /api/stripe/webhook route that handles: 
   - customer.subscription.created → update subscriptions table
   - customer.subscription.updated → update status
   - customer.subscription.deleted → block access
5. Add middleware that checks subscription status — redirect to /billing if expired
6. Create /billing page with upgrade button and Stripe customer portal link

Price ID: [colar o price ID do Stripe aqui]
```

-----

## 13. MONETIZAÇÃO

- **Trial:** 15 dias grátis sem cartão
- **Pro:** $29/mês após trial
- Stripe cobra automaticamente
- Usuário gerencia pelo Stripe Customer Portal

-----

## 14. LISTA DE ESPERA ATUAL

11 pessoas interessadas. 6 emails coletados:

- [kelsofreelivin@hotmail.com](mailto:kelsofreelivin@hotmail.com)
- [ddflores1699@gmail.com](mailto:ddflores1699@gmail.com)
- [admin@uncleojstoycabin.com](mailto:admin@uncleojstoycabin.com)
- [crswogger2@gmail.com](mailto:crswogger2@gmail.com)
- [blkhwkdwnchs@aol.com](mailto:blkhwkdwnchs@aol.com)
- [arigamerman@gmail.com](mailto:arigamerman@gmail.com)

Quando o MVP estiver pronto, mandar email para esses 6 primeiro.

-----

**Qualquer dúvida técnica: usar Claude Code e descrever o problema em detalhes.**
