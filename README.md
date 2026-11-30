# conferencia-de-caixa

Treinamento técnico interativo **Conferência de Caixa | Ateky**, reunindo todo o fluxo operacional de conferência de CTOs em uma única aplicação web.

## Conteúdo do Projeto

- **Hero Cinematográfico**: apresentação inicial animada com GSAP + ScrollTrigger e mockup interativo.
- **Módulo 01 — Processo Helpdesk**: passo a passo completo da OS Helpdesk do Processo Conferência de Caixa (IXC, sequência de portas, prints reais com ampliação em lightbox e vídeo demonstrativo).
- **Módulo 02 — Caixas Lotadas, UNM & NetNumen**: deck interativo de 12 slides (com navegação por teclado, arraste, índice e modo apresentação em tela cheia) + Fluxo do Processo de Conferência atualizado.
- **Módulo 03 — Prática & Avaliação**: Checklist de Ouro, simulado interativo com feedback imediato e QR Code da avaliação final.

## Dependências

- **GSAP `3.12.5` + ScrollTrigger** (carregado via CDN no `index.html` e declarado no `package.json`).
- **serve** (`devDependencies`) para servir o projeto localmente via HTTP.

## Como Executar

### Opção 1: Via Node.js (recomendado)

```bash
npm install
npm start
```

Acesse `http://localhost:3000` no navegador.

### Opção 2: Abertura direta

Por ser uma página autocontida (`index.html`), também é possível abri-la diretamente no navegador ou publicá-la diretamente no **GitHub Pages**, **Vercel** ou **Netlify**.
