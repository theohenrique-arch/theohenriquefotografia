# AI Copilot Instructions — Portfolio de Fotografias Théo Henrique

## Visão Geral do Projeto

Site de portfólio profissional para fotógrafo. Estrutura: **HTML5 + CSS3 inline + vanilla JavaScript** (zero frameworks/dependencies). Sem build process, sem bundler — funciona ao abrir `index.html` direto no navegador.

**Objetivo**: exibir galeria de fotos organizadas em blocos temáticos (~10 fotos cada) com descrições editáveis de clientes.

## Arquitetura & Padrões

### Estrutura Visual
- **3 blocos de galeria** (Bloco 1, 2, 3) = seções `<section class="gallery-block" data-block="N">`
- **Grid responsivo**: 5 colunas (desktop) → 4 → 3 → 2 (mobile)
- **Design**: tema escuro profissional (cores `#0b0b0b`, `#0f0f0f`, branco; variáveis CSS em `:root`)
- **Lightbox**: modal fullscreen para visualizar foto em alta resolução

### Componentes Reutilizáveis
1. **Gallery Block** (`.gallery-block`)
   - Header com título + contador de fotos
   - Grid de 10 fotos sempre
   - Seção de descrição editável (contenteditable)
   - Estrutura: copie/cole blocos existentes para adicionar novos projetos

2. **Photo** (`.photo`)
   - Container com `data-src` (caminho da imagem)
   - Índice visual (1–10)
   - Placeholder SVG inline se imagem não carregar (`onerror` handler)
   - Efeitos hover: `translateY(-6px)` + `scale(1.06)`

3. **Lightbox** (`.lightbox`)
   - Modal overlay (`position:fixed; inset:0`)
   - Controlado por classe `.open` + `display:none/flex`
   - Fechar: ESC, clique fora, ou botão X

### Dados & Estado
- **Descrições editáveis**: `<div contenteditable="true" aria-label="...">`
- **Exportação**: função `exportDescriptions()` no console retorna JSON das descrições (útil para backup)
- **Ano dinâmico**: `<span id="year">` preenchido por JS (`new Date().getFullYear()`)

## Convenções de Código

### CSS
- **Variáveis CSS** (`:root`): `--bg`, `--panel`, `--muted`, `--accent`, `--glass` — modificar aqui para mudar tema
- **Nomes de classe**: kebab-case (`.gallery-block`, `.block-header`, `.photo`)
- **Media queries**: breakpoints fixos: 1100px, 900px, 640px
- **Gradientes**: sempre `linear-gradient(180deg, ...)` para profundidade visual

### HTML
- **Data attributes**: `data-block`, `data-src` para armazenar estado
- **Acessibilidade**: `tabindex="0"` em fotos + `keydown` handler para Enter/Space + `aria-label` em editáveis
- **Comentários úteis**: "Block template — you can copy..." indicam seções duplicáveis

### JavaScript
- **Vanilla JS**: `querySelectorAll().forEach()`, `addEventListener()`, `classList.add/remove()`
- **Funções globais**: `openLightbox()`, `closeLightbox()`, `exportDescriptions()`
- **Event delegation**: listeners em elementos `.photo` + lightbox global
- **Body overflow**: `document.body.style.overflow = 'hidden'` ao abrir lightbox (previne scroll)

## Fluxos Comuns

### Adicionar Novo Bloco de Fotos
1. Copiar seção inteira `.gallery-block` (veja comentário "Block template" na linha ~140)
2. Atualizar `data-block` (ex: `data-block="4"`)
3. Editar `.block-title` e `.block-sub` (projeto/cliente)
4. Garantir 10 `<div class="photo">` com `data-src="images/photo-N.jpg"`
5. Editar seção `.description` com nome do cliente
6. **Importante**: manter estrutura HTML exata — JS depende de seletores específicos

### Trocar Imagens
- Nomear fotos como `images/foto1.jpg` ... `images/foto10.jpg` (ou usar nomes diferentes se atualizar `data-src`)
- Respeitar **aspect ratio 4:3** (CSS: `aspect-ratio:4/3;`) — imagens serão `object-fit:cover`
- O `onerror` inline renderiza placeholder se imagem faltar (útil para debug)

### Personalizar Tema
- Editar variáveis CSS em `:root` (linhas 10–15)
- Cores principais: `--bg` (fundo), `--accent` (texto), `--muted` (texto secundário)
- Efeitos glass: ajustar `--glass` (rgba com baixa opacidade)

### Editar Descrições
- Clicar diretamente no texto dentro `.description .text`
- Salvar manualmente (copiar/salvar em arquivo) ou usar `exportDescriptions()` no console para backup JSON

## Dependencies & Ferramentas

- **Nenhuma dependency externa** ✓ (HTML puro, CSS, JS vanilla)
- **Browser**: qualquer navegador moderno (Chrome, Firefox, Safari, Edge)
- **Abrir**: simplesmente arrastar `index.html` pro navegador ou usar Live Server

## Notas para IA

1. **Estrutura preditível**: blocos galeria idênticos facilitam automação (copiar/colar blocos com regex ou DOM manipulation)
2. **Sem compilação**: editar arquivo direto, mudar é imediatamente visível no navegador
3. **Segurança XSS**: `contenteditable` é seguro aqui (apenas dados do proprietário), mas se adicionar entrada de usuário, sanitizar com `textContent` não `innerHTML`
4. **Responsividade**: sempre testar em 3+ breakpoints (teste `max-width` 640px, 900px, 1100px+)
5. **Performance**: CSS inline (bom), grid com `gap:12px` mantém visualização limpa mesmo com 30+ fotos
