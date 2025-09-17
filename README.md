# CompraFácil+ — Versão editada

Esta é uma cópia do projeto **CompraFácil+** com pequenas melhorias aplicadas automaticamente:
- Tema de cor azul (variáveis CSS em `css/styles.css`).
- Logo SVG inline no cabeçalho (`index.html`).
- Carrinho persistente em `localStorage` e modal de checkout de exemplo (`js/app.js`).
- Função `placeOrder()` gera um pedido de teste (considere integrar com um backend real).
- Arquivos principais: `index.html`, `css/styles.css`, `js/app.js`.

### Próximos passos recomendados
1. Substituir o SVG pelo seu logo final (na tag do header).
2. Integrar gateway de pagamento (Mercado Pago, PagSeguro, Stripe) no backend.
3. Criar rota de backend para criação de pedidos e webhook para confirmação de pagamento.
4. Ajustar imagens e textos dos produtos em `js/app.js`.

### Como testar localmente
Abra `index.html` no navegador (é um site estático). Para integração com pagamentos você precisará de um backend (Node, PHP, etc).