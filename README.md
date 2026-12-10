# Fluxo: mapa de alagamentos em Belém

Versão web do app **Fluxo**. As pessoas veem e relatam alagamentos e outras ocorrências em um mapa. Trabalho escolar. As ocorrências marcadas como "Exemplo" são fictícias.

## O que o site faz

- **Ocorrências:** mapa real (OpenStreetMap, via Leaflet), busca por local ou tipo, filtros, confirmação de ocorrências e apagar o próprio relato.
- **Alertas:** risco geral de alagamento e lista de alertas ativos, calculados a partir das confirmações.
- **Relatar:** o usuário escolhe o tipo, marca o local no mapa (ou usa a localização do aparelho) e publica. O formulário valida os campos.
- **Baixar app:** página com os botões das lojas (ainda desativados, "em breve") e prévias das telas do app.

Os relatos ficam salvos no navegador (`localStorage`).

## Estrutura

```
index.html   estrutura (HTML5 semântico)
style.css    estilos, layout e responsividade
script.js    mapa, filtros, busca, alertas, formulário
assets/      logo e telas do app
```

## Como abrir

Dê dois cliques em `index.html`. Precisa de internet, por causa do mapa e das fontes.

## Colocar os links das lojas

Em `index.html`, na seção "Baixar app", troque os dois `<button class="loja" disabled>` por links, por exemplo:

```html
<a class="loja" href="LINK-DA-LOJA">Google Play</a>
```
