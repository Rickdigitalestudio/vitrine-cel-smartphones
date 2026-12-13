# Vitrine Cel Smartphones — e-commerce conceito

E-commerce **azul/branco de smartphones com checkout e rastreio**, inspirado na referência 0032 do plano de sites do Estúdio Rick Digital. Marca e modelos são próprios e inventados (linhas Orbit, Nimbus, Vela e Pulso) — **nenhuma marca/modelo de terceiros**; preços e especificações são de **demonstração** (conceito/modelo).

**URL prevista:** https://rickdigitalestudio.github.io/vitrine-cel-smartphones/

## O que funciona
- Catálogo de 8 modelos demo com busca instantânea (sem acento), filtros por armazenamento (64–512 GB) e câmara (50/108/200 MP+), teto de preço por slider e ordenação (preço/câmara/bateria)
- Comparador lado a lado de 2 modelos, com vencedor assinalado por item
- Sacola lateral (gaveta): quantidades, remover, frete demo (grátis acima de R$ 999), desconto demo por pagamento (Pix −10%, boleto −5%, cartão até 12x)
- Checkout de demonstração com validação de nome/CEP, parcelas calculadas e geração de código de pedido demo `VC-DEMO-XXXX`
- Rastreio simulado com 5 etapas, barra de progresso e botão para avançar a simulação (código de exemplo `VC-DEMO-2026`)
- Finalizar/enviar resumo pelo WhatsApp (11) 98942-6415
- Premium: hero azul com 3 telefones em profundidade/parallax, brilho animado, chips flutuantes, tilt 3D e shine nos cards, reveal ao rolar; tudo respeita `prefers-reduced-motion`

## Estrutura
- `index.html` — ficheiro único autocontido (CSS+JS inline, produtos em SVG, sem imagens externas)
- `cover.svg` — capa 1200×630 (og:image / card do portfólio)
- `sitemap.xml`, `robots.txt`

Conceito criado pelo **Estúdio Rick Digital — Sites que Vendem**.
Portfólio: https://rickdigitalestudio.github.io/profissional-rickdutra/
