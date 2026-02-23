Deploy:

cd jiro_menu

flutter build web

cd build/web && npx vercel deploy --prod


Option 1 – Deploy from your machine (fastest)
cd jiro_menuflutter build webcd build/webnpx vercel deploy --prod
First time: log in to Vercel when prompted and create/link a project.
You’ll get a production URL when it finishes.

Welcome to the jirofs wiki!
Esquina
Cabe no bolso
Movimentação pelo Google e ifood
Tanto que vai dar de obra
Fluxo de pessoas
Google mapa horários de pico 
Ifood de um concorrente e número de avaliações nos últimos de 90 dias
2000 avaliações 90 dias = 4000 pedidos por mês


: verificar se stack do jiro está condizente com minha stack; criar tela do menu online estilo getin, nextjs vercel github

JIRO
Usuário
   ↓
Vercel ([Next.js](http://next.js/) + API)
   ↓
Supabase (PostgreSQL + Storage)