# Lanchonete / Pizzaria / Pastelaria — Starter (React + Node + MySQL)

Starter funcional mínimo com:
- **Front-end React (Vite)** com carrinho, checkout (Pix/Dinheiro/Cartão simulados) e dashboard admin.
- **Back-end Node.js + Express** com JWT, cupons, pedidos, produtos, categorias, config e SSE para pedidos em tempo real.
- **MySQL** com tabelas `produtos`, `categorias`, `cupons`, `pedidos`, `itens_pedido`, `config`, `users`.

## Requisitos
- Node 18+
- MySQL 8+

## Passo a passo (local)
1) Clone ou extraia o ZIP. Crie o banco:
```sql
CREATE DATABASE lanchonete CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```
2) Importe o schema e seed (ajuste credenciais se necessário):
```bash
mysql -u root -p lanchonete < backend/sql/schema.sql
mysql -u root -p lanchonete < backend/sql/seed.sql
```
3) Backend:
```bash
cd backend
cp .env.example .env
# edite DB_USER / DB_PASSWORD se necessário
npm i
npm run dev
```
A API sobe em `http://localhost:4001/api`.

4) Frontend:
```bash
cd ../frontend
cp .env.example .env
npm i
npm run dev
```
Abra `http://localhost:5173`.

### Acesso admin
Use: **admin@local / admin123** (criado no seed).

## Rotas principais (API)
- `POST /api/auth/login` → login admin (JWT)
- `GET /api/config` • `PUT /api/config` (admin)
- `GET /api/categorias` • `POST /api/categorias` (admin)
- `GET /api/produtos` • `POST /api/produtos` (admin) • `DELETE /api/produtos/:id` (admin)
- `GET /api/cupons/validate?code=...` • `POST /api/cupons` (admin)
- `POST /api/pedidos` (checkout) • `GET /api/pedidos` (admin) • `GET /api/pedidos/totals/today` (admin)
- `GET /api/orders/stream` (SSE para pedidos)

## Observações de segurança
- Senhas com **bcrypt**.
- **JWT** protege rotas admin; token enviado em `Authorization: Bearer`.
- Consultas usam `mysql2/promise` com bindings para evitar SQL injection.
- Helmet, CORS e rate limit habilitados.

## Pagamento simulado
No checkout selecione Pix/Dinheiro/Cartão. O backend cria o pedido com `status=pending`; a tela confirma o pedido (simulação).

## Estrutura
- `backend/src` → controllers, rotas, middleware, config, validações (Joi), SSE.
- `frontend/src` → pages (Home, Cart, Checkout, Login, Dashboard), contexts (Auth/Cart), api (Axios).

Pronto para evoluir: impressão de pedidos, cupons avançados, relatórios, delivery zones, etc.
