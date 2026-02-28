# Use cases
- https://drive.google.com/file/d/1mHh0JsymFbP1JJQjiIfnJQZltz0dKwVf/view?usp=sharing
- Instagram → linktree -> jiro-menu
- Use case padrão
🔥 Fluxo do Pedido (jiro-menu → jiro-kds)

Cliente faz pedido no jiro-menu

Pedido salvo no jiro-db

Cloud Function muda status para "novo" ???

jiro-kds escuta coleção orders

Quando aparece novo pedido → toca som + imprime

Cozinha muda para "preparando"

jiro-pos enxerga status

jiro-delivery recebe notificação quando sair para entrega

Tudo em tempo real via Firestore snapshot listener. ?

Como o sistema vai funcionar na prática
👨‍🍳 Garçom

Seleciona mesa

Adiciona produtos

Envia pedido

Pode editar antes de fechar

🍔 Cozinha

Tela dedicada:

Recebe pedido via WebSocket

Muda status:

Recebido

Em preparo

Pronto

💰 Caixa

Fecha conta

Divide pagamento

PIX / Crédito / Débito

Emite relatório diário

📦 Estoque

Ficha técnica do produto

Baixa automática de insumos

Cálculo de CMV

Alerta de estoque mínimo

Aqui entra seu lado programador forte 😄

# System design
- excalidraw
Se quiser transformar em SaaS
Multi-tenant (restaurant_id em tudo)
Sistema de assinatura
Stripe recorrente
Subdomínio automático:
nomedorestaurante.seusite.com
Separe por domínio:
```
/modules
   /auth
   /users
   /mesas
   /pedidos
   /estoque
   /financeiro
   /relatorios
```

# Cloud
- Frontend: vercel
- Backend: Vercel (verificar viabilidade de usar Railway ou Render depois) / Supabase 

# jirofs
- Melos (gerenciar monorepo Flutter)
- GitHub Actions para CI/CD

## apps
```
lib/
├── core/
├── modules/
│   ├── auth/
│   ├── order/
│   ├── product/
│   └── stock/
├── shared/
└── main.dart
```
Use:

Riverpod ou Bloc

Freezed para models

go_router para rotas

Firebase rules bem definidas

Multi-tenant (ESSENCIAL)

Já construa pensando assim:

restaurants/{restaurantId}/orders/{orderId}

### jiro_menu
MVP do Jiro WEB (Primeira versão)
Listagem de produtos
Carrinho
Finalizar pedido
Salvar pedido
Status do pedido
Sem pagamento online inicialmente.

- comanda deve ter 4 números além do QR code.
- jiro menu anota os pedidos e envia para o backend
- Exibe status da preoaracao do pedido dio to make http requests
- jiro kds tem a interface para visualizar os pedidos
- Atualize o status dos pedidos
- Notificações para novos pedidos
- Backend em nestjs: endpoints api restful e crud vercel 
- Autenticacao e autorizacao
- Banco de dados postgres supabase
- Websockets para atualizacao em tempo real
- Infra: aws, kafka para muitos pedidos e cache para melhorar dedempenho de consultas frequentes
- Textos cortados
- Exporta pdf
- Atomic design
Se quiser parecer nível Goomer:
Sticky carrinho inferior
Categorias com scroll horizontal
Animação suave
Skeleton loading
Imagens comprimidas
PWA (instalável)

### jiro_menu_totem
- Pré pago
- Takeout

#### Deploy
```
cd jiro-menu
flutter build web
cd build/web && npx vercel deploy --prod
```
- JIRO menu anota os pedidos e envia para o JIRO CORE
- Textos cortados

### jiro-db
ER model
Tabelas principais
- mesas
- pedidos
- pedido_itens
- produtos
- usuarios (garçom)

Status do pedido
- aberto
- enviado_cozinha
- em_preparo
- pronto
- entregue
- fechado

#### Arquitetura de dados
1. restaurant
- id
- logo
- slug
- whatsapp

2. categories
- id
- restaurant_id
- name
- order

3. products
- id
- category_id
- name
- description
- price
- image
- status: active, inactive

4. orders
Pedido
id
restaurant_id
itens (json ou tabela relacional)
valor_total
status
created_at
pedido_id
produto_id
quantidade
preco_unitario

estoque_movimentacoes
insumo_id
tipo (entrada/saida)
quantidade
motivo
financeiro_lancamentos
tipo (receita/despesa)
valor
categoria
forma_pagamento

Gerar link:
https://wa.me/5511999999999?text=PEDIDO_FORMATADO

4. order_items
users

tables
deliveries
stock_entries
stock_outputs
recipes (ficha técnica)
suppliers
nfe_entries
cash_register

### jiro-api
- Vercel
- Atualize o status dos pedidos
- Backend em nestjs: endpoints api restful e crud vercel 
- Websockets para atualizacao em tempo real
- Autenticacao e autorizacao
- Redis
- Kafka
```
modules/
   auth
   tenants
   users
   mesas
   pedidos
   cozinha
   estoque
   financeiro
   relatorios
   pagamentos
```

### jiro-kds
- Exibe status da preoaracao do pedido dio to make http requests
- jiro kds tem a interface para visualizar os pedidos
- Notificações para novos pedidos

### jiro-pos

### jiro-chef
Entrada de notas
1) Cupom fiscal (leitor e parser NF)
2) Entrada no estoque
3) Dados da entrada na nuvem
4) Faturamento bruto
Dashboard de vendas
CMV automático (baseado na ficha técnica)
Entrada de NF
Controle de estoque
DRE simplificado

### jiro-recipes
1) CVM automático 
2) Ficha técnica

### jiro-bi
Previsão de faturamento do dia
Average delivery time
Average check size
Most popular orders
Most popular ordering times
Target locations
Faturamento diário
Ticket médio
Produto mais vendido
CMV
Margem bruta
Ranking de garçons

### jiro-delivery

## packages
- core
- design system
- data_models
- services
- repositories

# Stack
- Flutter
- NestJS / Jest
- Websockets via NestJS
- PostgreSQL
- Prisma
- Redis
- Docker
- Docker compose e kubernetes
- Sentry

# Architecture
- Monorepo

# Tools
- Eslint
- Prettier
- Commitzen

# Hardware
tablet
impressora térmica de rede (Ethernet / Wifi)
pinpad

# Risks

# Tests 
- verification, integration, system, security

# Release plan
