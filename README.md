# Portfólio · Júlio César Daronco

Site pessoal em HTML, CSS e JavaScript puro. Não tem framework nem etapa de build.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O site inteiro: estrutura, estilos e scripts |
| `julio.webp` | Foto recortada usada na abertura |
| `cazanotto.webp` | Print do sistema da Cazanotto, com os nomes dos clientes ocultos |
| `tesoureiro-*.webp` | Telas do Meu Tesoureiro, com dados de exemplo |
| `marreta-*.webp` | Telas do app da Atlética Marreta, com dados de exemplo |

## Rodar no computador

Abra o terminal nesta pasta e rode:

```bash
npx serve .
```

Depois acesse o endereço que aparecer (normalmente http://localhost:3000).

Dá pra abrir o `index.html` com dois cliques, mas aí o navegador bloqueia o efeito da foto em caracteres de código e mostra uma versão alternativa, com a foto em verde. Pelo servidor, o efeito completo aparece.

## Colocar no ar

```bash
npx vercel
```

Na primeira vez, a Vercel pede login e algumas confirmações. Para publicar a versão final:

```bash
npx vercel --prod
```

## Onde mexer

- **Textos em português e inglês:** no objeto `T`, dentro do `<script>` no fim do `index.html`. Cada texto da página tem um `data-i="chave"`, e a chave aponta para `T.pt` e `T.en`.
- **Projetos:** cada um é um `<article class="proj">` dentro de `#projetos`.
- **Links de contato:** seção `#contato`.
- **Cores:** variáveis no começo do primeiro `<style>` (`--mint`, `--coral`, `--pink`, `--sun`, `--blue`).
- **Foto:** troque o `julio.webp` por outra imagem com fundo transparente e as mesmas proporções (650 × 1040).
