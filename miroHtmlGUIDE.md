## Estilo de Código
**Princípio**: Brevidade e eficiência mas sem **Sem minimificação**.
- Ternários em atribuições, aninhar 2-3 níveis se legível
- Short-circuit: `value || default`, `condition && execute()`, `obj?.prop ?? fallback`
- Destructuring inline: `const {ip, headers} = req`, entre outros
- Arrow sem chaves para retorno direto: `map(x => x * 2)`
- Template literals sobre concatenação
- Early return sem else desnecessário
- Comparações implícitas quando apropriado: `if (arr.length)`
- Encadear 2-3 métodos: `arr.filter().map()`
- Objetos shorthand: `{ip, ua}`
- Spread para merge/clone
- Regex inline, extrair const se complexo
- Funções auxiliares se reutilizado 2+ vezes
- Evitar variáveis intermediárias óbvias
- Top-level await para inicialização
- Resumindo o principio: Brevidade e eficiência sobre convenções tradicionais

## 🎨 Estilos
FrameWORK PetiteVue: lembrar que ele não tem todas funcionalidades do Vue.
**NÃO usar classes CSS**. Estilos via **atributos HTML**:
Concizo assim como o javascrit:
- **Verificar** sempre o CSS ja exisente no pVueTabs.js
- **Aproveitar** o CSS do pVueTabs se o prompt é para um módulo de aba ou para o pVueTabs.js principal.
- **Estilo Visual**: Minimalista tipográfico, fonte monospace, contraste alto (#333/#fff), bordas sutis (#999), hover suave (0.2s), feedback visual imediato.
- **Botões**: Estilo unificado replicável via atributo `[btn]` - borda, padding, hover/active states, transições. Evitar inline styles exceto casos únicos.
- **Layout Horizontal**: Abas e controles lado a lado (flexbox), não empilhados. Aproveitar viewport height (`height:100%`, `flex:1`, `min-height:0`).
- **Espaçamento Simétrico**: Gap/padding consistentes (10px/15px), evitar margins isolados, usar flexbox gaps.
- **Atributos customizados**: `[BTN]`, `[FLEXR]` vs classes.
- **Seletores**: `*[BTN]{...}`, `div[Hdr]>div{...}`.
- **Nomes curtos**: `FLEXR`, `G5`, `CLK`.
- **Atributos booleanos**: `[red]`, `[FLEX1]`.
- **Classes**: Apenas para estados dinâmicos (`.actv`).
- **CSS**: Compacto, sem espaços desnecessários.
- **Hierarquia HTML**: Estruturar o HTML para minimizar CSS, aproveitando o operador `>` e atributos combinados. E revisar quando necessário. 
- **Princípio**: Brevidade e eficiência sobre convenções tradicionais.

# Miro Resource Hub - Single File Edition

## 📦 What You Have

**One file**: `miro-resource-hub.html` (28KB)
- HTML + CSS + JavaScript all in one
- No dependencies except Font Awesome (CDN)
- Open in browser, works instantly

## 🚀 Quick Start

Just open `miro-resource-hub.html` in your browser. Done!

## ✏️ How to Add Resources

### Step 1: Open the file in a text editor

### Step 2: Find the `items` array (around line 300)

It looks like:
```javascript
items: [
    { id: 'yt-001', title: 'How to Build Diagrams...', ... },
    { id: 'yt-002', title: 'NEW Diagramming Format...', ... },
    // ... more items
]
```

### Step 3: Add your resource

Add a new object to the array:

```javascript
{ 
    id: 'yt-012',  // Unique ID (category-number)
    title: 'Your Video Title Here',
    description: 'One sentence description of what this teaches',
    url: 'https://www.youtube.com/watch?v=...',
    category: 'youtube',  // youtube, academy, blog, docs, official
    subjects: ['system', 'ai'],  // Pick from existing subjects
    type: 'youtube'  // Auto-detected, can override
}
```

### Step 4: Save and refresh browser

That's it! Your resource appears instantly with:
- ✅ YouTube embed (if YouTube URL)
- ✅ Correct tags and colors
- ✅ Working filters

## 📋 Resource Fields

| Field | Required | Example | Notes |
|-------|----------|---------|-------|
| `id` | ✅ | `'yt-012'` | Unique, format: `category-number` |
| `title` | ✅ | `'How to Build...'` | Displayed as card title |
| `description` | ✅ | `'Step-by-step tutorial...'` | 1-2 sentences |
| `url` | ✅ | `'https://youtube.com/...'` | Full URL |
| `category` | ✅ | `'youtube'` | youtube, academy, blog, docs, official |
| `subjects` | ✅ | `['system', 'ai']` | Array of subject keys |
| `type` | ❌ | `'youtube'` | Auto-detected from URL |

## 🏷️ Available Subjects

```
system      - System Design
aws         - AWS
network     - Network
uml         - UML
flowchart   - Flowchart
erd         - ERD
drawio      - Draw.io
ai          - AI Features
basics      - Basics
meeting     - Meetings
```

## 🎨 Customize Colors

Find `:root` in the `<style>` section (around line 11):

```css
:root {
    --miro-yellow: #FFD02F;      /* Primary accent */
    --miro-blue: #4262FF;        /* Secondary */
    --miro-dark: #0a0a1a;        /* Background */
    --miro-card: #12122a;        /* Card background */
}
```

Change any hex color and save.

## 📐 Change Grid Layout

Find `.cards-grid` in CSS (around line 145):

```css
.cards-grid {
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 16px;
}
```

- Change `320px` to make cards wider/narrower
- Change `gap` for spacing between cards

## 🌟 Edit Beginner Section

Find `renderBeginner()` function (around line 490):

```javascript
renderBeginner() {
    const beginnerIds = ['yt-001', 'ac-001', 'yt-011', 'off-001', 'ac-003', 'off-010'];
    // Change these IDs to different resources
}
```

Replace with any resource IDs you want to feature.

## 🔍 Find Resource IDs

Search for `id: '` in the file to see all available resources:
- `yt-001` to `yt-011` - YouTube videos
- `ac-001` to `ac-006` - Academy courses
- `off-001` to `off-010` - Official pages
- `blog-001` to `blog-005` - Blog posts
- `docs-001` to `docs-005` - Documentation

## 💡 Code Style Notes

The JavaScript follows these principles:
- **Brevity**: Ternaries, short-circuit operators, destructuring
- **No minimification**: Still readable
- **Efficient**: Arrow functions, template literals, spread operator
- **Practical**: Early returns, implicit comparisons when appropriate

Example patterns used:
```javascript
// Ternary
const media = ytId ? `<div>...</div>` : '';

// Short-circuit
idx > -1 ? arr.splice(idx, 1) : arr.push(value);

// Destructuring
const {id, title, description, url, category, subjects, type} = item;

// Template literals
`<span class="card-tag ${category}">${catName}</span>`

// Arrow with direct return
.map(([key, {name, icon}]) => `<button>...</button>`)

// Optional chaining
const match = url.match(/pattern/);
return match?.[1] || null;
```

## 🐛 Troubleshooting

**YouTube video not embedding?**
- Check URL format: `youtube.com/watch?v=` or `youtu.be/`
- Verify video ID is correct

**Resource not showing?**
- Check category matches exactly (case-sensitive)
- Verify all subjects exist in the subjects list
- Check for typos in ID

**Filters not working?**
- Open browser console (F12) for errors
- Verify subject keys are spelled correctly

## 📊 File Structure

```
miro-resource-hub.html
├── <head>
│   ├── Meta tags
│   ├── Font Awesome CDN
│   ├── Google Fonts
│   └── <style> (CSS)
├── <body>
│   ├── HTML structure
│   └── <script>
│       ├── RESOURCES data
│       ├── Utility functions
│       └── App object
```

## 🚀 Deploy Anywhere

This is a static HTML file - deploy to:
- GitHub Pages
- Netlify
- Vercel
- Any web server
- Local file system (file://)

## 📝 Example: Adding a New Resource

```javascript
// Find this in the items array:
{ id: 'yt-011', title: 'Mastering Miro...', ... },

// Add after it:
{ 
    id: 'yt-012',
    title: 'Advanced Miro Techniques',
    description: 'Deep dive into advanced Miro features and workflows.',
    url: 'https://www.youtube.com/watch?v=ABC123DEF456',
    category: 'youtube',
    subjects: ['system', 'ai'],
    type: 'youtube'
},

// Save, refresh browser, done!
```

## 💾 Backup Before Editing

```bash
cp miro-resource-hub.html miro-resource-hub.html.backup
```

## 🎓 Learn More

- **Font Awesome Icons**: https://fontawesome.com/icons
- **CSS Grid**: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout
- **JavaScript Template Literals**: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals
