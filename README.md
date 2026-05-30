# Laboratório de Layout Flexbox com Fontes Locais e Menu de Âncoras

Este é um projeto de estudos focado em consolidar conceitos avançados de estruturação de layouts responsivos utilizando **CSS Flexbox**, sem a dependência de frameworks externos.

## 🚀 Tecnologias e Conceitos Aplicados

- **CSS Flexbox Avançado**: Estruturação de grade fluida que se adapta dinamicamente de 1 até 6 blocos por linha dependendo do tamanho da janela do usuário.
- **Navegação por Âncoras**: Sistema de paginação vertical onde cada grupo de blocos atua como uma "página cheia" (`100vh`) no computador, centralizada verticalmente e alinhada milimetricamente através de `scroll-margin-top`.
- **Fontes On-Board (Self-Hosted)**: Implementação local da fonte futurista *Nasalization* utilizando 4 variações (`Regular`, `Italic`, `Bold`, `Bold-Italic`) em formato otimizado `.woff2`.
- **Otimização de Performance**: Uso da propriedade `preload` no HTML para priorizar o carregamento da fonte principal e evitar oscilações visuais de renderização (FOIT).
- **Responsividade Híbrida**: Layout em lista otimizado para polegares em telas pequenas que se transforma em formato card para desktops.

## 📁 Estrutura do Repositório

- `index.html`: Estrutura semântica dividida em seções e grupos ancorados.
- `style.css`: Gerenciamento completo de eixos Flexbox, Media Queries e registro de fontes locais.
- `fonts/`: Arquivos de fontes locais protegidos e gerenciados de forma otimizada.
- `.gitignore`: Filtro de arquivos temporários do sistema operacional (`.DS_Store`, `Thumbs.db`).

## 🛠️ Como Executar Localmente

1. Clone o repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador de internet moderno.
3. Use o painel de inspeção (`F12`) para simular a quebra de linhas e responsividade.

---
*Projeto desenvolvido para fins de estudo e fixação de fundamentos de engenharia front-end.*
