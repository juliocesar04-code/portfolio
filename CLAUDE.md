# Portfólio do Júlio

Portfólio pessoal de desenvolvedor web e designer. Site estático em um único `index.html`, sem framework e sem build. Responda e escreva os textos do site em português do Brasil, com tom humano e natural.

## Estrutura

- `index.html`: o site inteiro. Cada seção tem seu próprio `<style>` logo antes do HTML dela, e o único `<script>` fica no fim do `<body>`.
- `julio.webp`: foto recortada (fundo transparente, 650 × 1040).
- `cazanotto.webp`: print do sistema da Cazanotto com dados de clientes ocultos.
- `og.jpg` (1200 × 630): prévia do link no WhatsApp/LinkedIn. Gerada a partir de `_og/og.html`: com `npx serve .` rodando, abra `/_og/og.html` numa janela de 1200 × 630 e capture a tela.
- `favicon.svg` (monograma JD em traços) e os PNG `favicon-32.png` e `apple-touch-icon.png`, gerados por `_og/icons.html` (`renderIcons()`).
- `robots.txt` e `sitemap.xml`. Se o site ganhar domínio próprio, troque o endereço neles, no `canonical`, nas `og:` e no JSON-LD do `<head>`.
- `404.html`: página de erro no mesmo estilo da abertura. A Vercel serve ela sozinha em qualquer rota inexistente; por isso todo caminho nela começa com `/`. Textos no objeto `T` dela, nas duas línguas.
- `_og/` não vai para o ar (está no `.vercelignore`).

## Como a abertura funciona

- `#stage` tem duas camadas: `.layer.d` (lado design, fundo claro, foto colorida e manchas de tinta em SVG) e `.layer.c` (lado código, fundo escuro).
- A divisão é feita com `clip-path` em `#codeL`. A variável `tx` guarda o alvo e `x` segue com suavização dentro de `loop()`.
- O lado código desenha a foto em caracteres no `<canvas id="ascii">`. `build()` lê os pixels da foto e `draw()` redesenha a cada quadro, só da linha de divisão para a direita.
- Se a leitura de pixels falhar (arquivo aberto via `file://`), a classe `.nf` mostra a foto tingida de verde no lugar do canvas.
- Tudo respeita `prefers-reduced-motion`.

## Textos e idiomas

Todo texto visível tem `data-i="chave"`. Os textos ficam no objeto `T` (`T.pt` e `T.en`) no script. Ao adicionar ou mudar um texto, atualize as duas línguas.

## Regras

- Mobile first: confira em 375px e em 1440px antes de dar uma mudança por terminada.
- Sem frameworks e sem build, a menos que o Júlio peça.
- Não invente números, resultados ou depoimentos. As telas do Meu Tesoureiro e da Atlética Marreta são ilustrações, marcadas como "ilustração da interface".
- Decidido em 19/12/2026: as ilustrações ficam. Não há print real possível sem expor dados: o painel do Meu Tesoureiro exige login pelo WhatsApp e mostra dados de usuários, a página de vendas dele usa só uma montagem de chat, e o sistema da Atlética Marreta é privado do cliente. Só troque por print se o Júlio mandar imagens já limpas na pasta `prints/` (fora do ar pelo `.vercelignore`).
- Nada de dados reais de clientes em prints.

## Rodar e publicar

- Local: `npx serve .`
- Vercel: `npx vercel` e depois `npx vercel --prod`
