# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e versionamento [SemVer](https://semver.org/lang/pt-BR/).

## [2.0.0] - 2026-12-10

### Adicionado

- Hub `index.html` com seleção por cards e abas, mantendo o estado de cada jogo em iframe.
- Seis jogos em `jogos/`: Nuvem Diner, Nuvem Chef, Nuvem Hunt, Nuvem Racing, Nuvem Builder e Nuvem Fashion.
- Painel de acessibilidade ♿ em todas as páginas (alto contraste, texto maior, reduzir animações), com preferências salvas em `localStorage`.
- Suporte a toque e layout responsivo auditado em 390×844.
- `.nojekyll` para publicar os HTMLs sem processamento do Jekyll.

### Alterado

- O repositório passou de `nuvem-diner` para `nuvem-games-clf-c02`.
- O `index.html` agora é o hub; o Diner virou `jogos/nuvem-diner.html`.
- O botão 🏠 dos jogos volta ao hub via `postMessage` (dentro do iframe) ou `../index.html` (aberto direto).

## [1.0.0] - 2026-12-05

### Adicionado

- Nuvem Diner: jogo de atendimento estilo Penguin Diner para fixação de serviços AWS no nível CLF-C02.
