# JIRO MENU (Garçom)
É o app padrão do salão do restaurante. Comanda deve ter 4 números além do QR code.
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

# JIRO MENU TOTEM
- Pré pago
- Takeout

## Deploy
```
cd jiro_menu
flutter build web
cd build/web && npx vercel deploy --prod
```
- JIRO menu anota os pedidos e envia para o JIRO CORE
- Textos cortados

# JIRO DB
supabase

# JIRO CORE
- Vercel
- Atualize o status dos pedidos
- Backend em nestjs: endpoints api restful e crud vercel 
- Websockets para atualizacao em tempo real
- Autenticacao e autorizacao
- Redis
- Kafka

# JIRO KDS
- Exibe status da preoaracao do pedido dio to make http requests
- jiro kds tem a interface para visualizar os pedidos
- Notificações para novos pedidos

# JIRO POS

# BACKLOG

PLAN / RISKS wiki
REQ wiki
SYSDESIGN excalibur
TESTS verification, integration, system, sexurity

jIro chef
Entrada de notas
1) Cupom fiscal (Okaizen parser NF)
2) Entrada no estoque
3) Dados da entrada na nuvem
4) Faturamento bruto

jiro cost sheet
1) CVM automático 
2) Ficha técnica

jiro bi
Average delivery time
Average check size
Most popular orders
Most popular ordering times
Target locations

Jiro menu
Atokic design

stack
Android
Nestjs
Postgres
Sequelize
Jest
Redis
Docker
Docker compose e kubernetes
Eslint
Prettier
Commitzen
Postgres
NoSQL
Microsserviços
Sentry

Hardware
tablet
impressora
pinpad

ER model
Use cases
Fluxo de pedido de delivery: Instagram →[ www.broncodelivery.com](http://www.broncodelivery.com/) → link para delivery cambui
DESIGN SYSTEM
https://betterprogramming.pub/building-design-systems-in-flutter-d52d66004070
theme store, regular text, title, regular text, link
https://medium.com/flutter/whats-new-in-flutter-3-10-b21db2c38c73


https://www.similarweb.com/pt/website/ifood.com.br/competitors/#:~:text=brOs%205%20principais%20concorrentes%20de,br%2C%20com%20816.1K%20visitas.
