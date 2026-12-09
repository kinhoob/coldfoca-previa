# Cold Foca GastroBar — demo (site + operação)

Demonstração estática (sem backend) de cardápio digital com pedidos por QR de mesa, delivery e painel da equipe para o **Cold Foca GastroBar** (R. do Cupim, 166 — Graças, Recife). Identidade visual real a partir do Instagram [@coldfoca](https://www.instagram.com/coldfoca/).

**No ar (GitHub Pages):** https://kinhoob.github.io/coldfoca-previa/

- Cardápio: `/unidades/coldfoca/cardapio/`
- Delivery: `/unidades/coldfoca/delivery/`
- Área da equipe: `/unidades/coldfoca/admin/` (botão "Entrar na demonstração")

## Avisos

- **Demonstração:** os pedidos ficam só no navegador (localStorage), com faixa "Demonstração" e botão "Reiniciar demo". Nada sai do aparelho.
- **Preços e itens são ilustrativos** — o Cold Foca não tem cardápio digital público; os nomes dos drinks são reais (post "Os drinks mais pedidos") e os preços são estimativas.
- Imagens: fotos reais dos posts públicos do Instagram; logo = foto de perfil. Embutidas como data URI em `imgs-a.js`/`imgs-b.js` (limite de upload binário no fluxo de publicação).
- Base: flux template (porta estática do kawache-hamburgueria-demo).
