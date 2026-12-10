# Prumo · Resumo do mês

Tela do **Prumo**, app de educação e organização financeira do Projeto Fintech da FIAP (Análise e Desenvolvimento de Sistemas).

- **Aluno:** Gustavo Pontarollo da Rosa
- **RM:** 574627
- **Atividade:** Fase 4 · Muito estilo sem sofrimento e Rede Social dos Desenvolvedores

A tela **Resumo** mostra a situação do mês do usuário: receitas, despesas e saldo, o gráfico de despesas por categoria, os últimos lançamentos, a meta de reserva de emergência e a próxima parcela a vencer. Ela foi recriada a partir das telas desenhadas no Figma.

![Tela Resumo no computador](docs/print-computador.png)

<img src="docs/print-celular.png" alt="Tela Resumo no celular" width="320">

## Como abrir

1. Baixe o projeto (botão **Code → Download ZIP**) ou o .zip da entrega.
2. **Extraia** o .zip (botão direito → Extrair tudo).
3. Dê dois cliques em `index.html`.

Não precisa instalar nada nem ter internet. Com internet, as fontes Sora e Manrope carregam do Google Fonts; sem internet, a página usa as fontes do sistema.

> Abrir o `index.html` por dentro do .zip, sem extrair, deixa a página sem estilo, porque o Windows não leva junto a pasta `css`.

## Estrutura

```
index.html        estrutura da tela (classes do Tailwind CSS)
css/style.css     CSS gerado pelo Tailwind CSS v4, usado pela página
src/input.css     fonte do Tailwind: cores, fontes e componentes da identidade visual
img/favicon.svg   ícone da aba
docs/             prints da tela para este README
```

## Tecnologias

- **HTML5** semântico, separado do CSS.
- **Tailwind CSS v4**: o CSS foi gerado a partir de `src/input.css` e salvo em `css/style.css`, por isso a página abre direto pelo arquivo, sem CDN e sem JavaScript.
- **Ícones e gráfico em SVG**, feitos à mão, sem bibliotecas.

## Identidade visual

| Item | Padrão |
|------|--------|
| Fundo e cards | `#0A1119` e `#131B26`, borda `#2C3644` |
| Verde (marca, receitas) | `#2CBAAE` |
| Âmbar (botão principal, metas) | `#F6A131` |
| Coral (despesas, vencimentos) | `#F27263` |
| Fontes | Sora (títulos e valores) e Manrope (textos) |
| Bordas arredondadas | 8 px (chips), 12 px (botões), 16 px (cards) |

## Responsividade

Funciona sem JavaScript, só com as classes responsivas do Tailwind:

- **Celular:** tudo em uma coluna; o menu lateral abre pelo botão ☰ (checkbox + label).
- **Tablet (768 px+):** os três indicadores lado a lado.
- **Computador (1024 px+):** menu lateral fixo.
- **Telas grandes (1280 px+):** gráfico e últimos lançamentos lado a lado.

## Gerar o CSS de novo (opcional)

Só é preciso se as classes do HTML forem alteradas:

```
npx @tailwindcss/cli -i src/input.css -o css/style.css
```
