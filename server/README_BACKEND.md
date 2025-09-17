# Backend (CompraFácil+)
Este backend minimal em Node.js / Express serve o frontend e fornece endpoints para criar preferências de pagamento (Mercado Pago) e receber webhooks.

## Instalação
1. Entre na pasta `server`:
   ```bash
   cd server
   npm install
   ```
2. Configure a variável de ambiente `MP_ACCESS_TOKEN` com seu Access Token do Mercado Pago (opcional para testes).
   ```bash
   export MP_ACCESS_TOKEN='SEU_ACCESS_TOKEN_AQUI'
   ```
3. Inicie:
   ```bash
   npm start
   ```
O servidor roda por padrão em `http://localhost:3000` e serve o frontend estático.

## Endpoints principais
- `POST /api/create_preference` — Cria preferência de pagamento. Body: `{ cart, customer }`. Retorna `{ payment_url, orderId }`.
- `POST /api/webhook` — Webhook para atualizações (configure no painel do Mercado Pago).
- `GET /api/orders` — Lista pedidos salvos (JSON).
- `GET /admin/orders` — Página simples para ver pedidos (demo).

## Avisos
- Este backend é para demonstração / staging. Em produção, use autenticação no painel, armazene pedidos em banco de dados real e valide notificações do Mercado Pago.
