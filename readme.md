🌊 Avatar Characters Project
Este é um projeto front-end interativo desenvolvido para listar e gerenciar personagens do universo de Avatar. A aplicação consome dados dinamicamente para exibir cards de personagens com funcionalidades de interação, como sistema de favoritos e animações suaves.

🚀 Funcionalidades
Listagem Dinâmica: Os personagens são carregados via JavaScript em um layout de grid responsivo.

Sistema de Favoritos: Clique no ícone de coração para favoritar/desfavoritar um personagem (com feedback no console).

Design Imersivo: Fundo personalizado, tipografia temática e efeitos de degradê inspirados na estética de Avatar.

Interatividade (Hover Effects): Cards que se destacam ao passar o mouse, com elevação e sombras dinâmicas.

Animações: Efeito de onda no título principal e transições suaves nos elementos da interface.

🛠️ Tecnologias Utilizadas
HTML5: Estrutura semântica das páginas.

CSS3: Estilização avançada utilizando:

CSS Grid: Para o layout responsivo dos cards.

Flexbox: Para alinhamento interno dos elementos.

Keyframes: Para animações de texto.

JavaScript (ES6+): Manipulação do DOM e lógica de favoritar personagens.

📂 Estrutura de Pastas
Plaintext
/
├── index.html          # Página principal
├── static/
│   └── style.css       # Estilização completa
├── Js/
│   └── carregar_dados.js # Lógica de carregamento e favoritos
└── img/                # Assets de imagem (Avatar background, etc)


🎨 Destaques do Código
Layout Responsivo
O CSS utiliza grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)), o que permite que o site se adapte automaticamente a qualquer tamanho de tela, desde celulares até monitores UltraWide.

Lógica de Favoritos
JavaScript
const toggleFavorite = function(event) {
    const icon = event.currentTarget;
    icon.classList.toggle('favorited');
    // Alterna entre coração preenchido e vazio
}