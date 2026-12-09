# ferramentas-animacao

10 ferramentas gratuitas de código aberto para animação, motion graphics e efeitos — lista curada a partir de post do Instagram (@guilhermemorais.ia, 8 dez 2026).

> Não precisa de programa caro pra fazer animação. Todos os projetos abaixo são open source e estão no GitHub. A maioria é programa de desktop: instala pelo site oficial ou pela página de Releases do projeto, não precisa compilar o código.

## A lista

| # | Ferramenta | Pra quê serve | Repositório |
|---|------------|---------------|-------------|
| 1 | **OpenToonz** | Animação 2D completa (uma versão dele foi usada pelo Studio Ghibli) | [opentoonz/opentoonz](https://github.com/opentoonz/opentoonz) |
| 2 | **Friction** | Motion graphics em vetor, alternativa ao After Effects | [friction2d/friction](https://github.com/friction2d/friction) |
| 3 | **FreeMoCap** | Captura de movimento com câmera comum | [freemocap/freemocap](https://github.com/freemocap/freemocap) |
| 4 | **Synfig Studio** | Animação 2D com esqueleto (rigging) | [synfig/synfig](https://github.com/synfig/synfig) |
| 5 | **Effekseer** | Efeitos de explosão, fogo e magia | [effekseer/Effekseer](https://github.com/effekseer/Effekseer) |
| 6 | **Theatre.js** | Animação pra deixar site vivo (biblioteca JS) | [theatre-js/theatre](https://github.com/theatre-js/theatre) |
| 7 | **Pencil2D** | Cartoon desenhado à mão, 2D simples | [pencil2d/pencil](https://github.com/pencil2d/pencil) |
| 8 | **OpenVDB** | Fumaça e fogo de cinema (biblioteca C++) | [AcademySoftwareFoundation/openvdb](https://github.com/AcademySoftwareFoundation/openvdb) |
| 9 | **SVG.js** | Gráficos animados no navegador (biblioteca JS) | [svgdotjs/svg.js](https://github.com/svgdotjs/svg.js) |
| 10 | **Natron** | Composição de vídeo, estilo After Effects/Nuke | [NatronGitHub/Natron](https://github.com/NatronGitHub/Natron) |

## Como instalar

- **Programas de desktop (1, 2, 3, 4, 5, 7, 10):** baixa o instalador no site oficial do projeto ou na aba **Releases** do repositório no GitHub. Windows, macOS e Linux na maioria.
- **Bibliotecas pra site (6, 9):** instala com npm — `npm install @theatre/core` (Theatre.js) e `npm install @svgdotjs/svg.js` (SVG.js). Não precisa baixar o repositório inteiro.
- **Biblioteca C++ (8):** OpenVDB é pra quem desenvolve software de VFX, não é um programa pra abrir e usar.

## Observação

- O repositório público do Theatre.js está sem commits novos desde agosto de 2024 (o time moveu o desenvolvimento da versão 1.0 para um repositório privado temporariamente). Funciona, mas leve isso em conta antes de adotar num projeto novo.
