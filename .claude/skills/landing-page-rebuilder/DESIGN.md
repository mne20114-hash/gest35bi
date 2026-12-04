# Skill de Designer de Animações + Web Designer 3D

## 1. Skill de Designer de Animações

### Princípios de animação para LP

- **Purpose over decoration**: cada animação deve guiar o olhar ou recompensar a ação
- **60fps first**: use `transform` e `opacity` — nunca animar `width`, `height`, `top`, `left`
- **Respeite `prefers-reduced-motion`**: envolva animações em media query
- **Easing natural**: `cubic-bezier(0.16, 1, 0.3, 1)` (ease-out spring) para entradas
- **Blobs e formas decorativas nunca vazam**: elementos absolutos com `right`/`left` negativos ou maiores que a tela criam scroll horizontal no mobile, mesmo com `overflow-x: hidden` no body. Coloque o hero (ou a seção que os contém) com `overflow: hidden`

### Kit de animações prontas (CSS puro)

```css
/* ── Utilitários base ── */
@media (prefers-reduced-motion: no-preference) {
  .anim-fade-up   { opacity: 0; transform: translateY(32px); }
  .anim-fade-in   { opacity: 0; }
  .anim-scale-in  { opacity: 0; transform: scale(0.92); }
  .anim-slide-left{ opacity: 0; transform: translateX(-40px); }

  .anim-active {
    animation: animIn 0.6s cubic-bezier(0.16,1,0.3,1) both;
  }
  @keyframes animIn {
    to { opacity: 1; transform: none; }
  }
}

/* Ativa via Intersection Observer (ver JS abaixo) */
```

```js
// Scroll-trigger universal
const io = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('anim-active');
      io.unobserve(e.target);
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('[class*="anim-"]').forEach(el => io.observe(el));
```

### Micro-interações no CTA

```css
.btn-cta {
  transition: transform 0.18s ease, box-shadow 0.18s ease;
}
.btn-cta:hover {
  transform: translateY(-3px) scale(1.03);
  box-shadow: 0 12px 32px rgba(0,0,0,0.25);
}
.btn-cta:active {
  transform: translateY(0) scale(0.98);
}

/* Pulse contínuo para chamar atenção */
@keyframes pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(var(--accent), 0.5); }
  50%       { box-shadow: 0 0 0 12px rgba(var(--accent), 0); }
}
.btn-cta-pulse { animation: pulse 2s ease infinite; }
```

### Parallax suave (hero background)

```js
window.addEventListener('scroll', () => {
  const y = window.scrollY;
  document.querySelector('.hero-bg').style.transform = `translateY(${y * 0.4}px)`;
}, { passive: true });
```

### Contador animado (números de prova social)

```js
function animateCount(el) {
  const target = +el.dataset.target;
  const duration = 1800;
  const start = performance.now();
  const update = (now) => {
    const t = Math.min((now - start) / duration, 1);
    const ease = 1 - Math.pow(1 - t, 3);
    el.textContent = Math.floor(ease * target).toLocaleString('pt-BR');
    if (t < 1) requestAnimationFrame(update);
  };
  requestAnimationFrame(update);
}
// HTML: <span class="counter" data-target="12847">0</span>
```

---

## 2. Skill Web Designer 3D

> Esta seção é a base. O treinamento completo, com cada técnica extraída de vídeo (3.1 a 3.15, incluindo 3.15-B), está na seção 3.

### Paleta e tokens de design

```css
:root {
  /* Cores — substituir pelos da marca */
  --bg:        #0a0a0f;
  --surface:   #12121a;
  --accent:    79, 70, 229;   /* indigo-600 em RGB para usar em rgba() */
  --accent-2:  236, 72, 153;  /* pink-500 */
  --text:      #f0f0f8;
  --muted:     #6b6b8a;

  /* 3D */
  --depth-1:   0 2px 8px rgba(0,0,0,0.4);
  --depth-2:   0 8px 32px rgba(0,0,0,0.5);
  --depth-3:   0 20px 60px rgba(0,0,0,0.6);
}
```

### Glassmorphism card

```css
.glass-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(16px) saturate(180%);
  -webkit-backdrop-filter: blur(16px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  box-shadow: var(--depth-2);
}
```

### 3D card tilt (hover)

```js
document.querySelectorAll('.card-3d').forEach(card => {
  card.addEventListener('mousemove', e => {
    const r = card.getBoundingClientRect();
    const x = (e.clientX - r.left) / r.width  - 0.5;
    const y = (e.clientY - r.top)  / r.height - 0.5;
    card.style.transform = `
      perspective(600px)
      rotateY(${x * 18}deg)
      rotateX(${-y * 18}deg)
      scale3d(1.04, 1.04, 1.04)
    `;
  });
  card.addEventListener('mouseleave', () => {
    card.style.transform = 'perspective(600px) rotateY(0) rotateX(0) scale3d(1,1,1)';
    card.style.transition = 'transform 0.5s ease';
  });
  card.addEventListener('mouseenter', () => { card.style.transition = 'none'; });
});
```

### Hero com gradiente mesh animado

```css
.hero {
  background:
    radial-gradient(ellipse 80% 60% at 20% 40%, rgba(var(--accent), 0.3) 0%, transparent 60%),
    radial-gradient(ellipse 60% 80% at 80% 60%, rgba(var(--accent-2), 0.2) 0%, transparent 60%),
    var(--bg);
  background-size: 200% 200%;
  animation: meshShift 8s ease infinite alternate;
}
@keyframes meshShift {
  from { background-position: 0% 0%; }
  to   { background-position: 100% 100%; }
}
```

### Botão 3D com profundidade

```css
.btn-3d {
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
  box-shadow:
    0 6px 0 rgba(0,0,0,0.4),
    0 12px 20px rgba(0,0,0,0.3);
}
.btn-3d:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 0 rgba(0,0,0,0.4), 0 18px 28px rgba(0,0,0,0.35);
}
.btn-3d:active {
  transform: translateY(4px);
  box-shadow: 0 2px 0 rgba(0,0,0,0.4), 0 4px 8px rgba(0,0,0,0.2);
}
```

### Checklist de qualidade visual

- [ ] Dark mode por padrão (bg #0a0a0f ou equivalente da marca)
- [ ] Hierarquia tipográfica: 3 tamanhos máx (hero / body / small)
- [ ] Contraste WCAG AA: texto sobre fundo ≥ 4.5:1
- [ ] Nenhum elemento sem `border-radius` (mínimo 8px)
- [ ] Sombras em camadas (`--depth-1/2/3`) — nunca só `box-shadow: 0 2px 4px`
- [ ] Imagens com `loading="lazy"` e `aspect-ratio` definido

---

## 3. Treinamento — Vídeos de Referência

### 3.1 Workflow: Sites Animados com Claude AI
*Fonte: "COMO CRIAR SITES ANIMADOS COM CLAUDE" — hCD7HhpszfA*

#### O problema padrão
Quando você pede um site ao Claude sem referências, ele entrega algo com "cara de ar" — layout genérico, sem personalidade, animações ausentes ou inconsistentes.

#### Os 3 recursos que transformam o resultado

**1. motionsites.ai** — biblioteca de heroes prontos com prompt copiável
- Acesse → filtre por "Hero" + "Popular" + "Gratuito"
- Escolha o hero que encaixa na proposta visual do produto
- Copie o prompt gerado pelo site

**2. pinstech.app** — referências visuais com acesso ao Figma
- Similar ao motionsites.ai, mas com arquivo Figma editável
- Permite copiar partes específicas e adaptar ao projeto

**3. Banco de animações CSS/JS** (referência criada pelo autor)
- 60+ animações prontas em CSS e JS
- O Claude usa como cardápio para escolher o que combina com cada seção

#### Prompt estruturado para Claude

```
Utilize essa animação de Hero como referência para a primeira dobra da minha página [colar código do hero].

Além disso, utilize as animações do banco de referência abaixo para complementar todas as outras seções. 
Escolha animações que combinem com o estilo do site e a proposta do produto.
Desejo que a experiência seja fluida — o usuário deve ter a sensação de que está rolando um site contínuo, sem quebras.
Ao aplicar o hero, combine a identidade visual ao componente, mantendo coerência em cores, tipografia e espaçamento.

[URL ou código do banco de animações]
[Código/link do site já existente]
```

**Resultado esperado com esse workflow:**
- Mouse tracking no hero
- Hover effects em todos os CTAs
- Scroll-triggered animations por seção
- Cards com parallax no mouseover
- Logo carousel com hover
- Letter-reveal on scroll
- Before/after comparison animation
- Menu color-swap ao cruzar seção escura→clara
- Pricing toggle animado
- Interatividade em elementos funcionais (checkboxes, aprovações)

#### Princípio do autor
> "A maior habilidade que você precisa ter é conseguir entender quais são as ideias que vão combinar dentro do seu site, que vai trazer a ideia para o cliente de que você teve cuidado e pensou muito bem em como casar as ideias para gerar fluidez."

#### Impacto no preço percebido
| Versão | Aparência | Preço que o cliente aceita |
|--------|-----------|---------------------------|
| Sem referência | Página branca genérica | ~R$ 500 |
| Com hero + banco de animações | Fluido, premium, responsivo | R$ 2.000–2.500 |

---

### 3.2 Integração 3D com Spline + HTML/CSS
*Fonte: "Build a Stunning 3D Website with HTML, CSS & Spline" — oskiEydAaok*

#### O que é Spline
Ferramenta browser-based de design 3D — sem software complexo, sem modelagem 3D avançada. Permite criar, animar e exportar objetos 3D com interatividade (cursor tracking, rotação, etc.) direto para a web.

#### Fluxo de integração

```
1. spline.design → criar conta grátis
2. Sidebar → Community → escolher objeto 3D
3. Clicar em Remix → customizar (ou usar pronto)
4. Play → Export → Public URL → Viewer
5. Copiar o embed code (spline-viewer + script)
6. Colar no HTML antes do </body>
```

**Embed code gerado:**
```html
<!-- No <head> ou antes de </body> -->
<script type="module" src="https://unpkg.com/@splinetool/viewer/build/spline-viewer.js"></script>

<!-- No <body> -->
<spline-viewer url="https://prod.spline.design/SEU-ID/scene.splinecode"></spline-viewer>
```

#### Posicionamento do objeto 3D

```css
.robot-3d {
  position: absolute;
  top: 0;
  right: -20%; /* leve overflow para esconder logo do plano gratuito */
  z-index: 1;
}
```

#### Responsividade do 3D

```css
/* Tablet */
@media (max-width: 1300px) {
  .robot-3d {
    transform: scale(0.8);
    margin-top: -20%;
    right: 2%;
  }
}

/* Mobile */
@media (max-width: 768px) {
  .robot-3d {
    transform: scale(0.6);
    right: -10%;
    top: auto;
    bottom: 0;
  }
}
```

#### Efeito de fundo: gradient + glow

```html
<img class="image-gradient" src="gradient.png" alt="">
<div class="layer-blur"></div>
```

```css
.image-gradient {
  position: absolute;
  top: 0;
  right: 0;
  opacity: 0.5;
  z-index: -1;
  pointer-events: none;
}

.layer-blur {
  position: absolute;
  top: 20%;
  right: 0;
  width: 30rem;
  height: 0;
  box-shadow: 0 0 120px 80px rgba(120, 60, 255, 0.3);
  rotate: 30deg;
  z-index: -1;
}
```

#### Badge/tag com gradiente animado

```css
.tag-box {
  position: relative;
  width: 18rem;
  height: 2.5rem;
  border-radius: 50px;
  background: linear-gradient(to right, #7c3aed, #3b82f6, #7c3aed);
  background-size: 200%;
  animation: gradient-animation 2.5s linear infinite;
  box-shadow: 0 0 20px rgba(124, 58, 237, 0.4);
}

.tag {
  position: absolute;
  inset: 3px;
  background: #000;
  border-radius: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: color 0.5s ease;
  cursor: pointer;
}

.tag:hover { color: #7c3aed; }

@keyframes gradient-animation {
  to { background-position: 200%; }
}
```

#### AOS (Animate On Scroll) — setup rápido

```html
<!-- No <head> -->
<link rel="stylesheet" href="https://unpkg.com/aos@next/dist/aos.css" />

<!-- Antes de </body> -->
<script src="https://unpkg.com/aos@next/dist/aos.js"></script>
<script>AOS.init();</script>
```

**Uso nos elementos:**
```html
<h1 data-aos="fade-down" data-aos-duration="1500">Título</h1>
<nav>
  <a data-aos="fade-down" data-aos-duration="1500">Link 1</a>
  <a data-aos="fade-down" data-aos-duration="2000">Link 2</a>  <!-- +500ms cascata -->
  <a data-aos="fade-down" data-aos-duration="2500">Link 3</a>
</nav>
<div data-aos="fade-zoom-in" data-aos-duration="1500">Hero content</div>
<spline-viewer data-aos="fade-zoom-in" data-aos-duration="2000"></spline-viewer>
```

**Gotcha importante — z-index e hover:**
```css
/* ERRADO: aplica z-index no header inteiro → bloqueia hover nos links abaixo */
header { z-index: 999; }

/* CORRETO: aplica somente nos elementos que precisam ficar acima */
nav a, .btn-signin { z-index: 999; position: relative; }
```

---

**Fontes**: *"COMO CRIAR SITES ANIMADOS COM CLAUDE" (hCD7HhpszfA, PT)* + *"Build a Stunning 3D Website with HTML, CSS & Spline" (oskiEydAaok, EN)* — 2 transcrições, ~36KB processados.

---

### 3.3 Site de Produto 3D com Scroll Animation + IA
*Fonte: "I Built an Animated Product Website in 10 Minutes using AI" — krBzfkpFPP8*

#### O resultado esperado
Site de produto com scroll-driven animation: o produto "surge" conforme o usuário desce a página — técnica usada por Apple, app builders e produtos tech premium. Funciona para qualquer produto físico (suco, garrafa, embalagem, device).

#### Stack completo

| Ferramenta | Função |
|------------|--------|
| **Google Whisk** ou Freepik Spaces | Gerar imagem do produto com prompt detalhado |
| **Freepik Kling 2.5** ou Flow | Animar o produto (start frame → end frame, 10s, 1080p) |
| **EZgif** | Converter o vídeo em sequência de JPGs (25 FPS) |
| **Google Anti-Gravity** | Montar o site com scroll animation usando os frames |
| **Netlify** | Deploy do site estático (pasta `out`) |

#### Pipeline passo a passo

**1. Gerar imagem do produto (Google Whisk / Freepik Spaces)**
```
Prompt de produto (exemplo mango drink):
"Cinematic product shot. [PRODUTO] centered in the image.
 Vibrant [COR] gradient background. High quality, glossy, 
 professional photography style. No text, no watermark."
```
- Gerar também uma versão **sem o produto** (só o fundo) → usada como start frame

**2. Animar o produto (Freepik Kling 2.5 ou Flow)**
```
Start frame: fundo sem produto
End frame: produto centralizado em destaque
Duração: 10 segundos | Resolução: 1080p
Prompt: cinematic assembly, dynamic vortex, [produto] popping up 
        from a glossy [material] swirl, smooth camera direction
```

**3. Converter vídeo → frames (EZgif)**
- Upload do vídeo → "Video to JPG"
- FPS: **25** → Download frames as ZIP
- Resultado: sequência numerada de JPGs

**4. Montar o site (Google Anti-Gravity)**
- Abrir Anti-Gravity → Open Folder → selecionar pasta do projeto
- Mover o ZIP com os frames para a pasta
- Usar prompt oneshot (ver abaixo) + referenciar o hash/pasta dos frames

**Prompt oneshot para Anti-Gravity:**
```
Build a scroll-based product website for [PRODUTO].
Use the frame sequence in /[pasta-dos-frames] for a scroll animation
where the product animates as the user scrolls down.
Style: dark background, premium, minimal text, 
       large product visual, smooth scroll experience.
Include: hero section with animation, features section, 
         flavor/variant switcher, CTA.
```

**5. Deploy no Netlify**
```bash
# No terminal do Anti-Gravity:
npm run build
# Gera a pasta /out

# No Netlify:
# Add new project → Deploy manually → Upload pasta /out
# → URL temporária gerada na hora
```

#### Técnica de scroll animation com frames
- Os frames do vídeo funcionam como um "flipbook" controlado pelo scroll
- Quanto mais o usuário desce, mais frames avançam → efeito de produto surgindo
- Muito mais profissional que um vídeo em loop
- Performance: frames JPG são leves e carregam progressivamente

#### Por que isso converte
- Mesmo efeito que Apple usa no iPhone — inspira confiança premium
- O produto "se apresenta" para o usuário de forma interativa
- Funciona para qualquer produto físico com boa foto
- Pode ser feito em < 10 minutos com IA

---

**Fonte**: *"I Built an Animated Product Website in 10 Minutes using AI (Google Anti-Gravity)" — krBzfkpFPP8 (EN)* — 1 transcrição, ~9KB processados.

---

### 3.4 Parallax 3D com Mouse (Multi-camadas)
*Fonte: "This Cool JavaScript Effect Will Make Your Website 3D!" — Yo3j_Dx4u7c*

#### O que é e por que usar
Efeito de profundidade 3D controlado pelo movimento do mouse: cada camada de imagem se move em velocidades diferentes, criando a ilusão de profundidade real. O resultado parece um ambiente 3D interativo feito só com HTML/CSS/JS.

#### Preparação das imagens (Photoshop)
1. Separar cada elemento da cena em uma camada PNG com fundo transparente (Background Eraser Tool)
2. Aplicar `Gaussian Blur` leve em camadas mais ao fundo (simula profundidade de campo)
3. Ajustar cores/fog em cada camada para coerência (Camera Raw, Color Balance)
4. Exportar cada camada como PNG individual numerada

#### Estrutura HTML
```html
<main>
  <!-- Camadas do fundo para frente — cada uma com class="parallax" -->
  <img class="parallax" data-speed-x="30" data-speed-y="15" data-speed-z="0"  data-rotation="0"  data-distance="-200" src="layer-bg.png">
  <img class="parallax" data-speed-x="27" data-speed-y="13" data-speed-z="0"  data-rotation="0"  data-distance="850"  src="layer-fog1.png">
  <img class="parallax" data-speed-x="22" data-speed-y="10" data-speed-z="5"  data-rotation="5"  data-distance="1200" src="layer-mtn-back.png">
  <img class="parallax" data-speed-x="15" data-speed-y="7"  data-speed-z="13" data-rotation="10" data-distance="1500" src="layer-mtn-mid.png">
  <img class="parallax" data-speed-x="8"  data-speed-y="4"  data-speed-z="32" data-rotation="15" data-distance="2000" src="layer-mtn-front.png">

  <!-- Camadas estáticas (sem class parallax) -->
  <img class="sun-rays"     src="layer-sun.png">
  <img class="black-shadow" src="layer-shadow.png">

  <!-- Texto -->
  <div class="parallax text-layer">
    <h2>Subtitle here</h2>
    <h1>Main Title</h1>
  </div>

  <!-- Vignette -->
  <div class="vignette"></div>
</main>
```

**Atributos `data-*` por camada** (fundo → frente, velocidades diminuem):

| Atributo | O que controla | Fundo | ... | Frente |
|----------|---------------|-------|-----|--------|
| `data-speed-x` | velocidade horizontal | 30 | ... | 8 |
| `data-speed-y` | velocidade vertical | 15 | ... | 4 |
| `data-speed-z` | profundidade (z-axis) | 0 | ... | 53 |
| `data-rotation` | rotação Y no mouse | 0 | ... | 20 |
| `data-distance` | posição inicial na animação reveal | -200 | ... | 2000 |

#### CSS base
```css
main {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}

.parallax {
  position: absolute;
  top: 50%;
  left: 50%;
  /* NUNCA remover este translate — é a base do cálculo JS */
  transform: translateX(-50%) translateY(-50%);
  transition: transform 0.45s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  pointer-events: none;
}

/* Vignette */
.vignette {
  position: absolute;
  z-index: 100;
  width: 100%; height: 100%;
  top: 0; left: 0;
  background: radial-gradient(ellipse at center,
    rgba(0,0,0,0) 65%,
    rgba(0,0,0,0.7) 100%);
  pointer-events: none;
}
```

#### JavaScript — Parallax core
```js
const parallaxEls = Array.from(document.querySelectorAll('.parallax'));

function update(cursorX = 0, cursorY = 0) {
  parallaxEls.forEach(el => {
    const speedX   = +el.dataset.speedX   || 0;
    const speedY   = +el.dataset.speedY   || 0;
    const speedZ   = +el.dataset.speedZ   || 0;
    const rotation = +el.dataset.rotation || 0;

    // Z-axis: direção depende de qual lado da tela a camada está
    const isInLeft  = el.getBoundingClientRect().left < window.innerWidth / 2 ? 1 : -1;
    const leftPx    = parseFloat(getComputedStyle(el).left);
    const zValue    = (cursorX - leftPx) * isInLeft * 0.1;

    // Rotação suave no eixo Y
    const rotateDeg = (cursorX / (window.innerWidth / 2)) * 20;

    el.style.transform = `
      translateX(calc(-50% + ${-cursorX * speedX / 100}px))
      translateY(calc(-50% + ${ cursorY * speedY / 100}px))
      perspective(2300px)
      translateZ(${zValue * speedZ / 100}px)
      rotateY(${rotateDeg * rotation / 100}deg)
    `;
  });
}

// Render inicial (sem mouse)
update(0, 0);

window.addEventListener('mousemove', (e) => {
  // Bloqueia movimento durante reveal animation (ver GSAP abaixo)
  if (typeof tl !== 'undefined' && tl.isActive()) return;

  const x = e.clientX - window.innerWidth  / 2;
  const y = e.clientY - window.innerHeight / 2;
  update(x, y);
});
```

#### GSAP — Reveal animation (camadas surgindo ao carregar)
```html
<!-- CDN antes de </body> -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
```

```js
const tl = gsap.timeline();

// Anima cada camada parallax (exceto o texto) subindo do fundo
const bgLayers = parallaxEls.filter(el => !el.classList.contains('text-layer'));

bgLayers.forEach(el => {
  const dist = +el.dataset.distance || -200;
  tl.from(el, {
    top: `calc(50% + ${dist}px)`,
    duration: 3.5,
    ease: 'power3.out'
  }, '1'); // todas começam em t=1s simultaneamente
});

// Texto: H1 sobe do rodapé
const h1 = document.querySelector('.text-layer h1');
tl.from(h1, {
  y: window.innerHeight - h1.getBoundingClientRect().top + 200,
  duration: 2,
  ease: 'power3.out'
}, '2.5');

// H2 desce do topo com fade
tl.from(document.querySelector('.text-layer h2'), {
  y: -150,
  opacity: 0,
  duration: 1.5
}, '3');

// Navbar e elementos estáticos fazem fade in
tl.from('.hide', { opacity: 0, duration: 1.5 }, '3');
```

#### Responsividade
```js
const main = document.querySelector('main');

function setMainHeight() {
  main.style.height = window.innerWidth > 725
    ? `${window.innerWidth * 0.6}px`
    : `${window.innerWidth * 1.6}px`;
}
setMainHeight();
window.addEventListener('resize', setMainHeight);
```

```css
/* Em telas < 725px: usar height em vez de width nas camadas */
@media (max-width: 725px) {
  .layer-bg    { width: initial; height: 310vh; }
  .layer-fog1  { width: initial; height: 280vh; }
  /* ... ajustar cada camada proporcionalmente */
}
```

**Regra de ouro para converter px → %**: divida o valor em px pela largura da tela de design (ex.: 1440px). `2800px / 1440 = 194.44%`. Para posições top: divida pela altura da janela de design.

---

**Fonte**: *"This Cool JavaScript Effect Will Make Your Website 3D!" — Yo3j_Dx4u7c (EN)* — 1 transcrição, ~60KB processados.

---

## 3.5 Carrossel com CSS Transitions + JavaScript Puro

> Técnica para criar sliders/carrosséis com animações direcionais usando CSS custom properties e JavaScript vanilla — sem bibliotecas externas.

**Fonte**: *"Projeto criativo com HTML, CSS e JavaScript: A criação de um site com animações" — AZ1drCVTDgs (PT)*

### Arquitetura HTML

```html
<section>
  <!-- Lista de itens: apenas 1 fica .active por vez -->
  <div class="list">
    <div class="item active">          <!-- item visível -->
      <div class="car-image">
        <img src="img/car1.png" alt="car">
      </div>
      <div class="content">
        <p class="car-information">Sole owner</p>
        <h2>Ferrari</h2>
        <p class="description">Lorem ipsum...</p>
        <button class="information">Saiba mais</button>
      </div>
    </div>
    <div class="item">...</div>  <!-- item oculto -->
    <div class="item">...</div>  <!-- item oculto -->
  </div>

  <!-- Botões prev/next fora da .list -->
  <div class="arrows">
    <button id="prev"><img src="img/arrow.svg"></button>
    <button id="next"><img src="img/arrow.svg"></button>
  </div>

  <!-- Indicadores de posição -->
  <div class="indicators">
    <div class="number">01</div>
    <ul>
      <li class="active"></li>
      <li></li>
      <li></li>
    </ul>
  </div>
</section>
```

### CSS — Estado Inicial (itens fora da tela)

```css
/* Variável CSS que controla a direção do slide */
.list {
  --calculation: 1;  /* 1 = direita → esquerda | -1 = esquerda → direita */
}

/* Todos os itens começam fora da tela */
.list .item {
  position: absolute;
  inset: 0;
  transform: translateX(calc(100vw * var(--calculation)));
  opacity: 0;
  transition: 0.7s;
}

/* Item ativo: posição final */
.list .item.active {
  transform: translateX(0);
  opacity: 1;
}

/* Imagem do carro: entra reta, depois inclina */
.list .item .car-image img {
  transform: rotate(0deg);          /* estado inicial (reta) */
  transition: 1s 0.3s;              /* delay 0.3s — espera o item entrar */
}
.list .item.active .car-image img {
  transform: rotate(-20deg);        /* estado final (inclinada) */
}

/* Textos entram com pequeno deslocamento X */
.list .item .content .car-information,
.list .item .content h2,
.list .item .content .description,
.list .item .content .information {
  transform: translateX(200px);
  opacity: 0;
  transition: 0.7s 0.5s;           /* transition + delay base */
}
.list .item.active .content .car-information,
.list .item.active .content h2,
.list .item.active .content .description,
.list .item.active .content .information {
  transform: translateX(0);
  opacity: 1;
}

/* Entrada em cascata: delay cresce a cada elemento */
.list .item .content h2           { transition-delay: 0.5s; }
.list .item .content .description { transition-delay: 0.7s; }
.list .item .content .information { transition-delay: 0.9s; }
```

### CSS — Utilitários

```css
/* Flipar seta do botão prev (mesma imagem, espelhada) */
.arrows button:nth-child(1) img {
  transform: scale(-1);
}

/* Sombra embaixo da imagem com ::before + blur */
.car-image::before {
  content: '';
  position: absolute;
  background: #000;
  width: 100%;
  height: 100px;
  top: 150%;
  left: 50px;
  border-radius: 50%;
  filter: blur(50px);
}

/* Dot ativo muda cor */
.indicators ul li { background: #bfff1b; transition: 0.3s; }
.indicators ul li.active { background: #fff; }
```

### JavaScript — Lógica do Carrossel

```js
const prevBtn   = document.getElementById('prev');
const nextBtn   = document.getElementById('next');
const container = document.querySelector('.container');   // <section class="container">
const items     = container.querySelectorAll('.item');
const indicators = document.querySelector('.indicators');
const dots       = indicators.querySelectorAll('li');

let active        = 0;
const firstPos    = 0;
const lastPos     = items.length - 1;   // automático — não fixar número

// Remove .active do item/dot atual e reaplica no novo
function setSlider() {
  // Remove item antigo
  container.querySelector('.item.active').classList.remove('active');
  // Remove dot antigo
  indicators.querySelector('li.active').classList.remove('active');
  // Adiciona no novo índice
  items[active].classList.add('active');
  dots[active].classList.add('active');
  // Atualiza número
  indicators.querySelector('.number').innerHTML = '0' + (active + 1);
}

nextBtn.onclick = () => {
  // Direção: da direita para esquerda (padrão)
  container.querySelector('.list').style.setProperty('--calculation', '1');

  // Avança índice (volta ao 0 ao chegar no fim)
  active = active + 1 > lastPos ? 0 : active + 1;
  setSlider();
};

prevBtn.onclick = () => {
  // Direção: da esquerda para direita (reverso)
  container.querySelector('.list').style.setProperty('--calculation', '-1');

  // Recua índice (vai ao último ao pressionar no primeiro)
  active = active - 1 < firstPos ? lastPos : active - 1;
  setSlider();
};
```

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **Variável CSS para direção** | `--calculation: 1 \| -1` + `calc(100vw * var(--calculation))` resolve direção sem duplicar CSS |
| **Estado inicial = fora da tela** | Todos os itens com `translateX(100vw)` + `opacity:0`; só o `.active` fica em posição |
| **Animação em cascata** | `transition-delay` crescente por elemento (0.3 → 0.5 → 0.7 → 0.9s) cria entrada sequencial elegante |
| **Uma imagem, dois sentidos** | `scale(-1)` em CSS espelha a seta sem precisar de arquivo extra |
| **Sombra com blur** | `::before` com `border-radius:50%` + `filter:blur()` = sombra orgânica sem `box-shadow` |
| **JS só gerencia classes** | Toda a animação é CSS; o JS apenas adiciona/remove `.active` — separação de responsabilidades |
| **lastPos automático** | `items.length - 1` — ao adicionar/remover itens no HTML, o JS se adapta sozinho |

---

## 3.6 Site 3D com Scroll: Locomotive Scroll + GSAP ScrollTrigger + Sequência de Imagens em Canvas

> Técnica dos sites "premium" (estilo Apple / Rejouice): o produto parece girar em 3D conforme o usuário rola a página — na verdade é uma **sequência de frames desenhada num `<canvas>`**, sincronizada ao scroll com GSAP.

**Fonte**: *"Create a 3D Animated Website Using HTML, CSS & JS | Scrolling Animations with Canvas" — n6UPwT2hf_g (legendas automáticas em Hindi; narração esparsa — trechos de código marcados como "(reconstruído)" seguem a implementação padrão descrita no vídeo)*

### Estrutura da página (10 seções empilhadas)

| Seção | Conteúdo | Técnica |
|-------|----------|---------|
| `#page1` | Hero com **vídeo de fundo** + nav + H1 grande no rodapé | `video autoplay loop muted` + `object-fit: cover` |
| `#page2` | Parágrafo grande que **"acende" palavra por palavra** ao rolar | Split em `<span>` + GSAP `stagger` + `scrub` |
| `#page3` | **Canvas com sequência de imagens** (produto girando) | `canvas` + array de `Image()` + ScrollTrigger `pin` |
| `#page4–6` | Blocos de texto centralizados (70% largura) | Tipografia grande, `margin-bottom` generoso |
| `#page7` | **Segundo canvas** + círculos concêntricos animados | Círculo `.circle` + `.circle-inner` com `scale` no scroll |
| `#page8` | Vídeo com `border-radius` + botão CTA | `position: absolute; top:50%; transform: translate(-50%,-50%)` |
| `#page9–10` | Layout esquerda/direita, cards | Flex `space-between` |
| Footer | Links sociais com **underline animado no hover** | `::after` com `width 0 → 100%` + `transition` |

### 1. Wrapper principal

```css
#main {
  position: relative;
  overflow: hidden;   /* nada vaza entre as seções, nada gera scroll lateral */
}
#page1 video {
  position: absolute;
  width: 100%;
  height: 100%;
  object-fit: cover;  /* vídeo preenche sem distorcer */
}
```

```html
<video autoplay loop muted playsinline src="hero.mp4"></video>
```

> **Regra**: sem `muted`, o navegador **não** dá autoplay. Sempre `autoplay loop muted playsinline`.

### 2. Integrar Locomotive Scroll com GSAP ScrollTrigger (reconstruído)

Os dois são poderosos, mas **não conversam sozinhos** — Locomotive "sequestra" o scroll nativo, então o ScrollTrigger precisa de um *proxy* que leia a posição dele.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/locomotive-scroll@4/dist/locomotive-scroll.min.css">
<script src="https://cdn.jsdelivr.net/npm/locomotive-scroll@4/dist/locomotive-scroll.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
```

```js
gsap.registerPlugin(ScrollTrigger);

const locoScroll = new LocomotiveScroll({
  el: document.querySelector('#main'),
  smooth: true
});
locoScroll.on('scroll', ScrollTrigger.update);

ScrollTrigger.scrollerProxy('#main', {
  scrollTop(value) {
    return arguments.length
      ? locoScroll.scrollTo(value, 0, 0)
      : locoScroll.scroll.instance.scroll.y;
  },
  getBoundingClientRect() {
    return { top: 0, left: 0, width: window.innerWidth, height: window.innerHeight };
  },
  pinType: document.querySelector('#main').style.transform ? 'transform' : 'fixed'
});

ScrollTrigger.addEventListener('refresh', () => locoScroll.update());
ScrollTrigger.refresh();
```

```html
<!-- Velocidade diferente por elemento = parallax gratuito -->
<div id="main" data-scroll-container>
  <h1 data-scroll data-scroll-speed="-2">Título que "flutua"</h1>
</div>
```

> **Gotcha**: toda animação ScrollTrigger dentro desse site precisa de `scroller: '#main'`, senão ela escuta o scroll nativo (que não se move).

### 3. Texto que acende palavra por palavra (#page2)

```js
// Quebra o texto em <span> — cada palavra vira um alvo animável
let clutter = '';
const h1 = document.querySelector('#page2 h1');
h1.textContent.split(' ').forEach(dets => {
  clutter += `<span>${dets} </span>`;
});
h1.innerHTML = clutter;

gsap.to('#page2 h1 span', {
  color: '#fff',            // começa cinza escuro (via CSS), termina branco
  stagger: 0.2,             // uma palavra depois da outra
  scrollTrigger: {
    trigger: '#page2 h1',
    scroller: '#main',
    start: 'top bottom',    // 1º valor = elemento, 2º = tela
    end: 'bottom top',
    scrub: 0.5              // acompanha o scroll nos dois sentidos
  }
});
```

```css
#page2 h1 { color: #333; }  /* estado "apagado" */
```

> **Leitura do `start`**: `'top bottom'` = quando o **topo do elemento** encosta no **fundo da tela**. O primeiro valor é sempre o elemento; o segundo, a viewport.

### 4. Sequência de imagens em canvas (#page3) — o efeito "3D" (reconstruído)

**Preparação dos frames**: exportar o vídeo do produto girando em imagens (ex.: EZgif, 25 fps → `frame_001.jpg … frame_067.jpg`; ver Seção 3.3).

```html
<div id="page3"><canvas></canvas></div>
```

```js
const canvas = document.querySelector('#page3 canvas');
const context = canvas.getContext('2d');

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
window.addEventListener('resize', () => {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
  render();
});

// Lista de URLs — uma por linha, na ordem dos frames
function files(index) {
  const data = `
    ./frames/frame_001.jpg
    ./frames/frame_002.jpg
    ...
  `;
  return data.split('\n').map(s => s.trim()).filter(Boolean)[index];
}

const frameCount = 67;        // = número EXATO de imagens; se for menor, a animação "trava" antes do fim
const images = [];
const imageSeq = { frame: 1 };

for (let i = 0; i < frameCount; i++) {
  const img = new Image();
  img.src = files(i);
  images.push(img);           // pré-carrega todos os frames
}

gsap.to(imageSeq, {
  frame: frameCount - 1,
  snap: 'frame',              // só números inteiros (não existe frame 3.7)
  ease: 'none',               // velocidade linear = proporcional ao scroll
  scrollTrigger: {
    trigger: '#page3',
    scroller: '#main',
    start: 'top top',
    end: '250% top',          // quanto maior, mais "lento" o giro
    scrub: 0.5
  },
  onUpdate: render
});

images[1].onload = render;    // desenha o primeiro frame assim que carregar

function render() {
  scaleImage(images[imageSeq.frame], context);
}

// Equivalente ao object-fit: cover, mas para canvas
function scaleImage(img, ctx) {
  const c = ctx.canvas;
  const hRatio = c.width / img.width;
  const vRatio = c.height / img.height;
  const ratio = Math.max(hRatio, vRatio);
  const centerShiftX = (c.width - img.width * ratio) / 2;
  const centerShiftY = (c.height - img.height * ratio) / 2;
  ctx.clearRect(0, 0, c.width, c.height);   // apaga o frame anterior (senão "suja")
  ctx.drawImage(img, 0, 0, img.width, img.height,
                centerShiftX, centerShiftY, img.width * ratio, img.height * ratio);
}

// Prende o canvas na tela enquanto a sequência toca
ScrollTrigger.create({
  trigger: '#page3',
  pin: true,
  scroller: '#main',
  start: 'top top',
  end: '250% top'
});
```

### 5. Círculos concêntricos (#page7)

```css
.circle, .circle-inner {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  border-radius: 50%;
}
.circle       { width: 30vw; height: 30vw; background: #6b2fd9; }
.circle-inner { width: 25vw; height: 25vw; background: #8e5cf0; } /* tom mais claro */
```

```js
gsap.to('.circle-inner', {
  backgroundColor: '#0a3bce',
  scrollTrigger: { trigger: '.circle', scroller: '#main', start: 'top center', end: 'bottom top', scrub: 0.5 }
});
gsap.to('.circle', {
  scale: 1.5,
  scrollTrigger: { trigger: '.circle', scroller: '#main', start: 'top center', end: 'bottom top', scrub: 0.5 }
});
```

### 6. Underline animado no hover (footer)

```css
.footer-link { position: relative; }
.footer-link::after {
  content: '';
  position: absolute;
  left: 0; bottom: -4px;
  width: 0; height: 2px;
  background: #fff;
  transition: width 0.4s ease;
}
.footer-link:hover::after { width: 100%; }
```

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **"3D" barato** | Não é WebGL — é um vídeo renderizado virado em frames JPG e desenhado no canvas conforme o scroll. Leve, funciona em qualquer navegador |
| **`frameCount` = nº real de imagens** | Se declarar menos frames do que existem, a animação para no meio; se declarar mais, carrega imagens inexistentes |
| **`snap: 'frame'` + `ease: 'none'`** | Frames inteiros e velocidade proporcional ao scroll — sem "pulo" nem aceleração artificial |
| **`clearRect` antes de `drawImage`** | Sem limpar, frames se sobrepõem e o produto fica com "rastro" |
| **`end` controla a velocidade** | `end: '250% top'` = o giro completo leva 2,5 telas de scroll. Aumente para girar mais devagar |
| **Proxy obrigatório** | Locomotive + ScrollTrigger só funcionam juntos via `scrollerProxy` e `scroller: '#main'` em cada animação |
| **Split em `<span>` + `stagger`** | Qualquer texto vira animação palavra-a-palavra; `scrub` faz o efeito reverter ao rolar para cima |
| **Vídeo de fundo** | Sempre `autoplay loop muted playsinline` + `object-fit: cover` |

---

## 3.7 Clone de Site de Agência (Sundown Studio): Microanimações em CSS + JS Puro

> Site de agência com visual minimalista e profissional, sem GSAP. O impacto vem de **microanimações sutis**: blobs com blur se movendo, faixa de texto rolando, pílulas com preenchimento, imagem que segue o hover e rodapé revelado por baixo.

**Fonte**: *"Animated Websites with HTML, CSS, and JS | Responsive | Front-End Minor Project 2024" — 6VbETTS67rM (Sheryians, cerca de 4h, legendas automáticas em hindi, lidas na íntegra)*

### Método: desconstruir antes de codar

1. **Desenhar as caixas** de cada seção e anotar o eixo flex de cada uma.
2. **Wappalyzer** mostra as bibliotecas do site original. No original eram Swiper, Lenis e jQuery; o clone troca Lenis por Locomotive e jQuery por JS puro.
3. **ColorZilla** para as cores e **Font Finder** para a fonte (Neue Haas Display).
4. **Vídeos**: Inspecionar → `<video src>` ou **DevTools → Network → Media** após recarregar. **Baixe o .mp4 e sirva localmente**, porque links do Vimeo expiram.
5. Favicon gerado no favicon.io.

### Arquitetura

```
#loader        fixo, z-index 999: 3 palavras se revezam e depois o loader sobe
#full-scr      menu mobile em tela cheia (fixo, top:-100%)
#fixed-image   imagem fixa que aparece no hover da lista
#main          wrapper do Locomotive: SEM height/width; position:relative; z-index:10
  #page1       nav (logo + pílulas) · #center (h3 à esquerda + h1 à direita) · <video> · #hero-shape (blobs)
  #page2       #moving-text (faixa rolando) · #page2-bottom (h1 + img/p) · #gooey
  #page3       #elem-container > .elem ×7 (faixa no hover + troca da imagem fixa)
  #page4       Swiper "centered auto"
  #page5       transparente, 100vh: "janela" para o footer
#footer        FORA do #main: fixed; bottom:0; z-index:9 (efeito cortina)
```

```js
const scroll = new LocomotiveScroll({ el: document.querySelector('#main'), smooth: true });
```

> **Gotcha**: o `#main` do Locomotive **não recebe** `height` nem `width`, porque o Locomotive controla o tamanho. As páginas usam `min-height: 100vh`, o que também resolve o vídeo que estoura a altura da página.

```css
/* Fonte local: um @font-face por peso, todos com o mesmo nome */
@font-face { font-family: new; src: url(./NeueHaasDisplay-Medium.ttf); }
@font-face { font-family: new; src: url(./NeueHaasDisplay-Light.ttf); font-weight: 100; }
@font-face { font-family: new; src: url(./NeueHaasDisplay-Roman.ttf); font-weight: 200; }
* { font-family: new; }
```

### 1. Pílula da navbar com preenchimento que sobe

```css
#nav-part2 { display: flex; gap: 1vw; }
#nav-part2 h4 {
  position: relative; overflow: hidden;
  padding: 10px 20px; border: 1px solid #0000003c; border-radius: 50px;
  font-weight: 500; font-size: 18px;
}
#nav-part2 h4::after {
  content: ""; position: absolute; left: 0; bottom: -100%;
  width: 100%; height: 100%; background: #000;
  border-radius: 50%;                 /* sobe arredondado... */
  transition: all .3s ease;
}
#nav-part2 h4:hover::after { bottom: 0; border-radius: 0; }  /* ...e fica reto ao chegar no topo */
#nav-part2 h4 a { position: relative; z-index: 9; color: #000; text-decoration: none; transition: all .3s ease; }
#nav-part2 h4:hover a { color: #fff; }
```

> O texto fica num `<a>` com `z-index` para **não ser coberto** pelo preenchimento.

### 2. Hero: texto + vídeo + blobs com blur

```css
#page1  { min-height: 100vh; position: relative; padding: 0 2vw; overflow: hidden; }
#center { height: 65vh; display: flex; align-items: flex-end; justify-content: space-between;
          border-bottom: 1px solid; padding-bottom: 2.5vw; }
#left h3   { width: 25vw; font-size: 1.8vw; line-height: 2vw; }
#center h1 { font-size: 10vw; line-height: 8vw; text-align: right; }
#page1 video { position: relative; width: 100%; border-radius: 30px; margin-top: 4vw; } /* relative = fica NA FRENTE dos blobs */

#hero-shape { position: absolute; width: 46vw; height: 36vw; right: 0; top: 65vh; }
#hero1 { width: 100%; height: 100%;
         border-top-left-radius: 50%; border-bottom-left-radius: 50%;
         background: linear-gradient(#fe320a, #fe3f0a); filter: blur(10px); }
#hero2, #hero3 { position: absolute; width: 30vw; height: 30vw; border-radius: 50%;
                 background: linear-gradient(#fe320a, #fe3f0a); filter: blur(25px); }
#hero2 { animation: anime2 3s linear infinite alternate; }
#hero3 { animation: anime1 4s linear infinite alternate; }
@keyframes anime2 { from { transform: translate(10%, -10%); } to { transform: translate(-10%, 10%); } }
@keyframes anime1 { from { transform: translate(55%, -3%); }  to { transform: translate(0%, 10%); } }
```

```html
<video autoplay loop muted src="video.mp4"></video>
```

### 3. Faixa de texto rolando (marquee) só com CSS

```css
#moving-text { overflow-x: auto; white-space: nowrap; }
#moving-text::-webkit-scrollbar { display: none; }
.con { display: inline-block; white-space: nowrap; animation: move 10s linear infinite; }
#moving-text h1 { display: inline-block; font-size: 9vw; }
#gola { display: inline-block; width: 70px; height: 70px; margin: 1vw 2vw;
        border-radius: 50%; background: #fe320a; }   /* bolinha separadora */
@keyframes move { from { transform: translateX(0); } to { transform: translateX(-100%); } }
```

```html
<div id="moving-text">
  <div class="con"><h1>EXPERIENCES</h1><div id="gola"></div><h1>CONTENT</h1><div id="gola"></div><h1>ENVIRONMENTS</h1><div id="gola"></div></div>
  <div class="con">…cópia idêntica…</div>
  <div class="con">…cópia idêntica…</div>
</div>
```

> **3 cópias idênticas** do bloco `.con`: quando a primeira sai da tela, a segunda já ocupa o lugar e o loop parece contínuo.

### 4. Blob que se deforma (translate + skew)

```css
#gooey {
  position: absolute; width: 32vw; height: 32vw; border-radius: 50%;
  top: 58%; left: 25%;
  background: linear-gradient(to top right, #fe320a, #fe9f0a);
  filter: blur(20px);
  animation: gooey 6s ease-in-out infinite alternate;
}
@keyframes gooey {
  from { transform: translate(10%, -10%) skew(0); }
  to   { transform: translate(-10%, 10%) skew(-12deg); }
}
```

> O `skew` deforma o círculo em oval enquanto ele anda. Ele **muda de forma** em vez de só se mover, e parece orgânico.

### 5. Lista de projetos: faixa que desce no hover + imagem fixa

```css
.elem { position: relative; overflow: hidden; height: 150px;
        display: flex; align-items: center; padding: 0 2vw;
        border-bottom: 1px solid #38383850; }
.elem h2 { position: relative; z-index: 9; font-size: 3vw; }
.overlay { position: absolute; left: 0; top: -100%; width: 100%; height: 100%;
           background: #fe320a; transition: all .2s; }
.elem:hover .overlay { top: 0; }

#fixed-image { position: fixed; left: 50%; top: 25%; width: 24vw; height: 30vw;
               border-radius: 10px; z-index: 99; display: none;
               background-size: cover; background-position: center; }
```

```html
<div id="elem-container">
  <div class="elem" data-image="img/projeto1.jpg">
    <div class="overlay"></div>
    <h2>Makers Studio HQ</h2>
  </div>
  <!-- … 7 itens, cada um com sua data-image … -->
</div>
```

```js
const elemC = document.querySelector('#elem-container');
const fixed = document.querySelector('#fixed-image');

elemC.addEventListener('mouseenter', () => { fixed.style.display = 'block'; });
elemC.addEventListener('mouseleave', () => { fixed.style.display = 'none'; });

document.querySelectorAll('.elem').forEach(e => {
  e.addEventListener('mouseenter', () => {
    fixed.style.backgroundImage = `url(${e.getAttribute('data-image')})`;
  });
});
```

> **`data-*` como fonte de verdade**: cada item guarda a própria imagem. Um único `forEach` atende quantos itens houver, sem `if` por item.

### 6. Carrossel Swiper "centered auto"

```js
function swiperAnimation() {
  new Swiper('.mySwiper', { slidesPerView: 'auto', centeredSlides: true, spaceBetween: 100 });
}
```

```css
#page4 { height: 60vh; }
.swiper { padding: 10vw 2vw; }
.swiper-slide { width: 30%; border-left: 1px solid #ccc; padding: 0 2vw; }  /* logo + texto */
```

Demo de origem: swiperjs.com/demos → "Centered auto" (aba Core). A paginação foi removida.

### 7. Footer revelado por baixo (efeito cortina)

```css
#main   { position: relative; z-index: 10; }        /* conteúdo rola POR CIMA... */
#page5  { height: 100vh; background: transparent; }  /* ...e a última página é uma "janela" */
#footer { position: fixed; bottom: 0; z-index: 9;     /* ...para o footer parado atrás */
          width: 100%; height: 105vh; background: #000; color: #fff;
          display: flex; flex-direction: column; justify-content: flex-end; padding: 1vw 3vw; }
#footer h1 { font-size: 23vw; }
#footer-bottom { height: 10vh; border-top: 1px solid #dadada; }
```

> **Gotcha**: o `#footer` fica **fora** do `#main`. Dentro do container do Locomotive, `position: fixed` não funciona.

### 8. Loader sem biblioteca

```html
<div id="loader">
  <h1>ENVIRONMENTS</h1><h1>EXPERIENCES</h1><h1>CONTENT</h1>
</div>
```

```css
#loader { position: fixed; top: 0; width: 100%; height: 100%; background: #000; z-index: 999;
          display: flex; align-items: center; justify-content: center; transition: all .7s ease; }
#loader h1 { position: absolute; opacity: 0; font-size: 4vw;
             color: transparent; background: linear-gradient(to right, orange, orangered);
             -webkit-background-clip: text;           /* texto com gradiente */
             animation: load 1s linear 1s; }
#loader h1:nth-child(2) { animation-delay: 2s; }
#loader h1:nth-child(3) { animation-delay: 3s; }
@keyframes load { 0% { opacity: 0; } 10% { opacity: 1; } 90% { opacity: 1; } 100% { opacity: 0; } }
```

```js
function loaderAnimation() {
  const loader = document.querySelector('#loader');
  setTimeout(() => { loader.style.top = '-100%'; }, 4200);  /* depois das 3 palavras, o loader sobe */
}
```

> **Gotcha**: é preciso declarar `top: 0` no CSS. Sem estado inicial, a transição não tem de onde partir e o loader **salta** em vez de subir.

### 9. Menu mobile com flag

```css
nav { position: relative; z-index: 100; }
nav h3 { display: none; }                    /* botão "Menu" só existe no mobile */
#full-scr { position: fixed; top: -100%; width: 100%; height: 100vh; z-index: 99;
            background: #000000b0; transition: all .5s; }
#full-div1 { height: 50%; background: #efeae3;
             border-bottom-left-radius: 20px; border-bottom-right-radius: 20px; }
```

```js
function menuAnimation() {
  const menu = document.querySelector('nav h3');
  const full = document.querySelector('#full-scr');
  const navimg = document.querySelector('nav img');
  let flag = 0;
  menu.addEventListener('click', () => {
    if (flag === 0) { full.style.top = 0;       navimg.style.opacity = 0; flag = 1; }
    else            { full.style.top = '-100%'; navimg.style.opacity = 1; flag = 0; }
  });
}
```

### 10. Responsivo: uma lista curta

Como tudo foi feito em `vw`/`vh` desde o início, o mobile só ajusta tamanhos e eixos:

```css
@media (max-width: 600px) {
  nav { padding: 0 5vw; }   nav img { height: 9vh; }   #page1 { padding: 0; }
  #nav-part2 { display: none; }
  nav h3 { display: block; padding: 3vw 5vw; border: 1px solid #dadada; border-radius: 50px;
           font-size: 4vw; font-weight: 200; }

  #center { height: 62vh; flex-direction: column-reverse; padding: 7vw 5vw 10vw; }
  #center h1 { font-size: 17vw; }
  #left h3   { font-size: 5.8vw; width: 80%; }
  #page1 video { width: 92%; margin-left: 4%; height: 70vh; object-fit: cover; object-position: center; }

  #hero-shape { width: 76vw; }   #gooey { width: 62vw; height: 62vw; }
  #gola { width: 25px; height: 25px; }   #moving-text h1 { font-size: 15vw; padding: 2vw; }

  #page2-bottom { flex-direction: column; height: 90vh; align-items: flex-start; padding: 10vw 4vw; }
  #page2-bottom h1 { font-size: 8.5vw; width: 100%; }
  #bottom-part2 { width: 70%; }   #bottom-part2 p { font-size: 3vw; }

  #loader h1 { font-size: 10vw; }
}
```

### Organização do JS

Cada efeito fica numa função nomeada, chamada no fim do arquivo:

```js
loaderAnimation();
menuAnimation();
swiperAnimation();
```

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **Desconstruir antes de codar** | Caixas e eixos por seção. Wappalyzer, ColorZilla, Font Finder e Network → Media revelam libs, cores, fonte e vídeos |
| **Unidades fluidas desde o início** | Tudo em `vw`/`vh`, então o responsivo vira uma lista curta num único `@media` |
| **Microanimação acima de animação chamativa** | Blob com blur, marquee de 10s e `skew` de 12° passam um ar premium sem pesar |
| **Blob orgânico** | `translate` diagonal + `skew` + `blur(20px)` + gradiente, com `infinite alternate` |
| **Marquee sem JS** | 3 cópias `inline-block` + `nowrap` + `translateX(0 → -100%)` linear infinito |
| **Hover com pseudo-elemento** | `::after` parte de `bottom:-100%` arredondado e fica reto ao subir. Pai com `overflow:hidden`, texto com `z-index` |
| **`data-*` guarda o conteúdo** | Cada item carrega a própria imagem. Um `forEach` serve N itens |
| **Footer cortina** | Footer `fixed` atrás do `#main` (z-index menor), última página transparente, footer fora do wrapper de scroll |
| **Loader sem biblioteca** | Keyframes 0/10/90/100%, delays escalonados com `nth-child`, `setTimeout` e estado inicial declarado |
| **Toggle com flag** | Variável 0/1 alterna o `top` do menu; a animação fica no CSS (`transition`) |
| **Assets locais** | Baixe vídeo e fonte para o projeto: links de terceiros (Vimeo) expiram |

---

## 3.8 Site 3D "Explodido" (Exploded View) com Scroll: Imagem → Vídeo → Frames → Anti-Gravity
*Fonte: "Build $10,000 AI 3D Websites in 10 Minutes (Google Anti-Gravity Full Tutorial)" — DJMsXSr1jec (EN, legenda automática, 10m17s)*

> Variação da 3.3: em vez do produto "surgindo", o produto **se desmonta** (exploded view) conforme o scroll. É o efeito de página de produto da Apple. O autor usa um fone de ouvido (Sony WH-1000XM6) como exemplo; serve para qualquer produto físico com partes (device, tênis, relógio, embalagem).

### O resultado esperado
- Hero com o produto montado, em formato **horizontal** (o hero é horizontal)
- Ao descer, o produto se abre em câmera lenta e as peças aparecem separadas
- Seções seguintes (tecnologia, specs, features) entram sobre o produto, com textos curtos e números grandes ("30 mm driver", "plastic-free packaging")
- Tudo controlado pelo scroll: o usuário pode parar em qualquer ponto da desmontagem

### Stack

| Ferramenta | Função |
|------------|--------|
| **Google Whisk** (a legenda grafa "Viscom/Visque"; pelo contexto, gerador de imagem do Google com "Subject" e galeria) | Gerar a imagem inicial (produto montado) e a final (exploded view) |
| **Google Flow** (modo *Frames to Video*) | Gerar o vídeo de transição entre a imagem inicial e a final |
| **EZgif** (*Video to JPG*) | Converter o vídeo em frames numerados |
| **Google Anti-Gravity** + **Node.js** | IDE que monta o site a partir de um prompt único e dos frames |
| **Gemini 3 Pro (high)** | Modelo recomendado no Anti-Gravity para o melhor resultado |

### Pipeline passo a passo

**0. Pacote de prompts (3 prompts)**
O autor prepara um documento com 3 prompts e cola o que precisar em cada etapa: (1) prompt universal de imagem de produto, (2) prompt de exploded view, (3) prompt de animação do Flow. Os textos originais estão num doc externo do autor; os modelos abaixo são reconstruídos pela descrição do vídeo, então ajuste ao seu produto.

**1. Imagem inicial: produto montado (Whisk)**
1. Salve uma foto boa do produto (busca no Google)
2. No Whisk, adicione a foto no campo **Subject**
3. Cole o prompt universal **com a descrição do produto**
4. No topo do prompt, peça a orientação: *"horizontal orientation, premium high-end product shot"*, porque ela serve ao hero
5. Gere e salve a melhor

```
[Orientação] Horizontal orientation. Premium, high-end product shot.
[Produto] <descrição: marca, modelo, cor, materiais>
Studio lighting, dark gradient background, glossy reflections,
photorealistic, centered, no text, no watermark.
```

**2. Imagem final: exploded view (Whisk)**
- Troque o prompt universal pelo prompt de **explosão** e gere
- Descarte as versões em que a explosão é grande demais ou as peças ficam sem sentido. O autor escolheu a mais controlada ("the explosion is too massive" foi motivo de descarte)
- Alternativa: gerar uma vista lateral e criar a animação com Veo

```
Exploded view of [PRODUTO]: all internal components floating
separated in mid-air, evenly spaced, same camera angle, same lighting
and background as the assembled shot. Technical showcase, photorealistic.
```

**3. Animar (Flow → Frames to Video)**
1. Novo projeto → **Frames to Video**
2. Primeiro frame = imagem montada; último frame = imagem explodida
3. Cole o prompt de animação e gere **2 versões de uma vez**
4. Escolha a melhor e baixe a versão **upscale**

```
Smooth the transition from the assembled product to exploded view.
Slow motion, professional internal tech showcase, Apple style animation,
high quality professional 3D explosion. Show slow, professional
disassembly of the parts before showing the exploded view.
```

> **Truque do prompt:** a IA não entende bem a palavra "explosion", então o prompt fala em *desmontagem lenta e profissional das peças antes de mostrar a vista explodida*. Se o resultado ficar ruim, refine o prompt e gere de novo. A primeira e a última imagem precisam estar **exatamente** como você quer, porque o vídeo é só a interpolação entre elas.

**4. Vídeo → frames (EZgif)**
- *Video to JPG* → suba o vídeo → **FPS = 30** → *Convert to JPG* → *Download frames as ZIP*
- Conta do autor: 30 fps × 8 s ≈ **240 frames**. Cada frame vira um ponto do scroll
- Nomeie o ZIP de forma clara (ex.: `exploded-view-<produto>`)

**5. Preparar o ambiente (uma vez só)**
```bash
# Instalar Google Anti-Gravity (DMG no macOS) e entrar com conta Google
# que tenha plano Pro (limites maiores)
# Instalar Node.js (nodejs.org) se ainda não tiver
```
- Crie uma pasta de projeto no desktop e **abra exatamente essa pasta** no Anti-Gravity
- Descompacte o ZIP de frames e copie a pasta de frames para dentro do projeto

**6. Gerar o site (um prompt só)**
- Cole o prompt do autor no painel direito, com o modelo **Gemini 3 Pro (high)**
- O texto original está no doc dele. Modelo reconstruído, com a mesma ideia do prompt oneshot da 3.3:

```
Build a scroll-driven 3D product website for [PRODUTO] using Next.js/Node.
Use the image sequence in /[pasta-dos-frames] as a scroll animation:
the product starts assembled in the hero and disassembles into an
exploded view as the user scrolls. Sections over the animation:
technology, key specs, sustainability, final CTA.
Style: dark, premium, Apple-like, large typography, minimal text.
```

**7. Rodar local**
```bash
cd <pasta-do-projeto>
npm install
npm run dev
# abrir o localhost que aparecer
```
- Deploy: mesmo fluxo do Netlify descrito na 3.3

### Resultado visto no vídeo
Seções "Technology redefined", "30 mm precision driver", "V1 integrated processor unlocks the full potential of noise cancelling" e "plastic-free packaging": cada uma é texto curto sobre o produto em movimento.

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **Dois frames bem escolhidos valem o vídeo** | Primeiro e último frame ditam o resultado. Gere várias versões e descarte as exageradas antes de animar |
| **Imagem do hero em horizontal** | Peça a orientação no prompt da imagem, para o hero não precisar de corte nem de fundo extra |
| **Mesma câmera, luz e fundo nas duas imagens** | Evita "pulo" visual na interpolação e deixa a desmontagem fluida |
| **Descreva o movimento, não o efeito** | "Desmontagem lenta e profissional das peças" funciona melhor que "explosão" |
| **Scroll como timeline** | 30 fps × ~8 s ≈ 240 frames; o scroll avança os frames, e o usuário controla o ritmo |
| **Texto mínimo, número grande** | Specs curtas (30 mm, V1, QN1) sobre o produto, no estilo Apple |
| **Um prompt único no Anti-Gravity** | O prompt oneshot + pasta de frames gera o site; depois é só rodar com `npm run dev` |
| **Modelo forte no passo do código** | Gemini 3 Pro (high) para a montagem; os limites do plano Pro da Google ajudam na geração de vídeo |
| **Preço percebido** | Pelo mesmo motivo da 3.1 e da 3.3: o efeito 3D do produto sustenta posicionamento premium |

### Quando usar na landing page rebuilder
- Produto físico com partes visíveis ou com apelo tecnológico (fone, relógio, tênis, device, cosmético com camadas)
- Página que precisa de "uau" no hero e prova de qualidade (alto ticket)
- Evitar em oferta digital/infoproduto sem objeto físico; use os efeitos das seções 3.4 a 3.7

---

**Fonte**: *"Build $10,000 AI 3D Websites in 10 Minutes (Google Anti-Gravity Full Tutorial)" — DJMsXSr1jec (EN)* — 1 transcrição (auto-gerada), ~10KB. Treinado só pela transcrição (sem frames). Os prompts originais ficam num doc externo do autor, por isso os blocos de prompt acima são modelos reconstruídos.

---

## 3.9 Site 3D Real (Modelo GLB + Three.js) Guiado por Scroll, Feito no Claude
*Fonte: "The NEW Era of 3D Websites is Finally Here.. (It's Insane)" — -0zReivPgBM (EN, legenda automática, 13m48s)*

> Diferença para a 3.3 e a 3.8: aqui **não é vídeo nem sequência de frames**. É um **modelo 3D de verdade** (`.glb`) renderizado no navegador com Three.js, que gira, escala e reage ao scroll. O exemplo do autor é um cookie ("Taste the sky" → "The difference"), mas vale para qualquer objeto.

### Pipeline: de 1 imagem a um site 3D

**1. Achar a ideia (1 imagem de referência)**
- Qualquer objeto: doce, produto, embalagem. Uma foto do Pinterest basta

**2. Gerar 4 vistas do objeto (frente, trás, esquerda, direita)**
- Ferramenta de imagem à escolha: GPT Image, Nano Banana, Gemini, ou o gerador do Figma
- Prompt: `Create me an image like this, but from front, back, left, and right view.`
- Se vier numa imagem só, recorte em 4 arquivos (no Figma: duplicar 4×, centralizar cada vista e exportar). Basta ter as 4 vistas, qualquer método serve
- Exporte em PNG ou JPEG numa pasta própria (ex.: `cookie-3d`)

**3. Imagem para modelo 3D (multi-view)**
- Use um gerador de 3D por imagem com modo **Smart Topology** + **Multi-view** (o autor não nomeia a ferramenta e diz que não é afiliado; a legenda só traz "smart topology")
- Suba frente, esquerda, direita e trás nos slots certos e clique em **Generate model**
- Confira o modelo girando: ele deve bater com as imagens
- **Exporte em GLB, resolução 1K ou 2K.** Para site basta; 4K é para outros usos e pesa
- Dica de velocidade: o GLB é pesado, então use a menor resolução que ainda passe qualidade

**4. Criar a base do site no Claude Code**
1. Claude → aba **Code** → **New** → escolha uma **pasta nova só para o projeto** (ex.: `cookie-site-3d`)
2. Anexe a imagem de referência e dê o primeiro prompt, **sem conteúdo ainda**, só estrutura de cenas:

```
Create me a website. It's going to be empty for now, I'll add content later,
but make sure the page doesn't actually scroll. Everything is pinned on the
screen and scrolling only drives the animation from scene 1 to scene 2.
Scene 1: a giant bold headline "TASTE THE SKY".
Scene 2: a headline "THE DIFFERENCE".
Transition: as you scroll, the headline letters scatter and fly off upwards.
```
- O autor usa um modelo mais simples (Opus) nessa etapa, porque o pedido é simples
- O primeiro rascunho vem bom, mas genérico

**5. Refinar com vídeo de referência + GLB**
- A IA entende **vídeo**, não só imagem. Grave ou baixe um vídeo da animação desejada e envie o `.mp4` junto com o `.glb`
- Alternativa sem upload: conectar o **MCP/conector do Motion Sites** no Claude (botão `+` → Connectors); o prompt do site de referência é importado direto. O Motion Sites tem prompts de sites completos (aba *Recent*)

```
Use this GLB file to animate in the website as given in the reference video.
Replace the font with "Passion One" (Google Fonts). For the secondary font use
Inter. Add the same navbar items as in the video.
```
- **Fontes:** se estiver no Google Fonts, basta dizer o nome. Não precisa de link
- Aqui use o modelo mais forte (high) porque a IA precisa "assistir" ao vídeo e montar a cena 3D

**6. Corrigir o escurecimento do 3D (problema comum)**
- O modelo 3D costuma renderizar **escuro e "sujo"** no Three.js. Peça: `apply tone mapping, required, without it the cookie renders dark and muddy`
- Se ainda escurecer: **tire um screenshot e envie à IA**. Ela devolve ajustes de cor, luz e exposição
- Use um modelo mais econômico nessas iterações de correção

**7. Iterar**
- Corrija em rodadas curtas: fonte, navbar, cor do modelo, textos. O autor diz que o que antes levava meses numa agência sai de um prompt, pelo custo de tokens

### Estrutura de cena (padrão "pinned")
```
- Página fixa (sem scroll nativo): scroll só dirige a timeline
- Cena 1: headline gigante + modelo 3D
- Transição: letras "explodem" e sobem; modelo gira/escala
- Cena 2: nova headline; modelo em outra posição/ângulo
- Mais cenas = mais pontos de scroll
```

### Divulgação (parte final do vídeo)
O autor usa o site como peça de aquisição de clientes no Twitter/X:
- **Gravar a tela** (ex.: CleanShot) rolando e interagindo com o mouse, para mostrar que é um site real
- **Texto do post, curto:** `build this with Claude and 3D`. Mais texto reduz o alcance
- **Marque no máximo 1 pessoa**
- Se alguém usar o prompt dele e marcá-lo, ele pode adicionar o prompt ao Motion Sites (acesso vitalício a quem for aceito)
- Para o contexto da skill: **o site que você reconstrói vira também criativo de prova social** para anunciar o serviço

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **Modelo 3D real vs. frames** | GLB + Three.js rotaciona livre e responde ao mouse. Frames (3.3/3.8) ficam presos a um caminho de câmera |
| **4 vistas = 1 modelo** | Frente, trás, esquerda e direita bastam para gerar o 3D via multi-view |
| **GLB leve para web** | 1K/2K. Resolução maior só pesa o carregamento |
| **Página fixa e scroll como timeline** | `Everything pinned`: o scroll avança cenas, não rola conteúdo |
| **Estrutura primeiro, conteúdo depois** | Primeiro prompt só com cenas e transição; textos entram depois |
| **Mostre em vídeo o que quer** | Um MP4 da animação de referência vale mais que a descrição; o conector Motion Sites evita o upload |
| **Nome da fonte, não link** | Google Fonts: Passion One (títulos) + Inter (secundária) |
| **Tone mapping no Three.js** | Sem ele o modelo fica escuro; se persistir, screenshot para a IA ajustar |
| **Modelo certo por etapa** | Modelo simples para o rascunho e para correções; modelo forte quando a IA precisa assistir ao vídeo |
| **Pasta por projeto** | No Claude Code cada site tem sua própria pasta |

### Quando usar na landing page rebuilder
- Oferta com **objeto/produto físico** ou mascote que possa virar modelo 3D
- LP de lançamento ou institucional com hero "uau" e poucas seções fixas
- Prefira 3.8 (frames) quando o produto "desmonta"; use 3.9 quando o usuário deve **girar/explorar** o objeto ou o modelo acompanhar a página inteira
- Atenção ao peso: GLB 1K/2K, lazy-load do canvas e fallback em imagem no mobile (ver checklist visual da seção 2)

---

**Fonte**: *"The NEW Era of 3D Websites is Finally Here.. (It's Insane)" — -0zReivPgBM (EN)* — 1 transcrição (auto-gerada), ~12KB. Treinado só pela transcrição (sem frames). A ferramenta de geração 3D não é nomeada na legenda, e os prompts são reconstruídos pela fala do autor.

---

## 3.10 Clone da Página do MacBook Pro (Apple): React + Three.js (R3F) + GSAP ScrollTrigger
*Fonte: "Master Creative Frontend in 2 Hours with React, Three.js & GSAP" — DEeaT6FxEws (JavaScript Mastery, EN, legenda automática, 2h21m)*

> Curso completo de **código** (diferente das 3.3, 3.8 e 3.9, que dependem de IA/ferramentas visuais). É a referência técnica para quando a LP precisa de **modelo 3D interativo (cor/tamanho/rotação) + vídeo no scroll + máscara + grid bento**. O vídeo também tem trechos de patrocinadores (hospedagem, revisor de código por IA, IDE com agente); o que vale para a skill é o que está abaixo.

### Seções da página (ordem do site da Apple)
1. **Navbar:** logo + links + 2 ícones (busca, carrinho); links somem no mobile
2. **Hero:** título em imagem + vídeo `hero.mp4` (autoplay, muted, playsInline) + botão "Buy" + preço ("from $1599 or $133/mo for 12 months")
3. **Product viewer 3D:** "Take a closer look", modelo girável, seletor de cor e de tamanho (14" / 16")
4. **Showcase:** vídeo fullscreen + máscara SVG que cresce no scroll, revelando o texto do chip (M4)
5. **Performance:** ícones de apps em volta do MacBook que se afastam no scroll
6. **Features ("See it all in a new light"):** MacBook fixo que **gira 360°** enquanto a tela troca de vídeo e os cards de feature surgem
7. **Highlights:** grid bento/masonry (4 cards) — "There's never been a better time to upgrade"
8. **Footer** semântico (links finais de compra/legal)

### Stack e setup
```bash
npm create vite@latest . -- --template react      # Vite + React (JS puro; TS é opcional)
npm i tailwindcss @tailwindcss/vite               # plugin no vite.config + @import "tailwindcss" no index.css
npm i three @react-three/fiber @react-three/drei  # 3D declarativo
npm i gsap @gsap/react                            # useGSAP + ScrollTrigger
npm i zustand clsx react-responsive               # estado global, classes condicionais, media query
```
- **Registrar o plugin uma vez**, no `App.jsx`: `import gsap from 'gsap'; import { ScrollTrigger } from 'gsap/all'; gsap.registerPlugin(ScrollTrigger);`
- Estrutura: `components/` (UI), `components/three/` (tudo que vive dentro do `<Canvas>`: lights, model switcher), `components/models/` (GLBs convertidos), `constants/index.js` (dados: links, posições, features), `store/index.js`
- **Dados fora do JSX:** `navLinks`, posições finais das imagens e a lista de features ficam em `constants` e são lidos com `.map()`
- Itens do mapa **sempre com `key`** e imagens com **`alt` significativo** ("performance image 1")

### Vídeo do hero
```jsx
const videoRef = useRef();
useEffect(() => { if (videoRef.current) videoRef.current.playbackRate = 2; }, []);
<video ref={videoRef} src="/videos/hero.mp4" autoPlay muted playsInline />
```
O "efeito de abertura do MacBook" é só um **vídeo otimizado**, não 3D em tempo real. Micro-animações devem ser rápidas (`playbackRate = 2`) para não passar sensação de site lento.

### Estado global (Zustand): cor, escala e textura da tela
```js
export const useMacBookStore = create((set) => ({
  color: '#2e2c2e', setColor: (color) => set({ color }),
  scale: 0.08,      setScale: (scale) => set({ scale }),
  texture: '/videos/feature-1.mp4', setTexture: (texture) => set({ texture }),
  reset: () => set({ color: '#2e2c2e', scale: 0.08, texture: '/videos/feature-1.mp4' }),
}));
```
Botões de cor (`#adb5bd` prata, `#2e2c2e` preto espacial) e de tamanho (`0.06` = 14", `0.08` = 16") só chamam os setters; `clsx` marca o botão ativo.

### Canvas 3D (React Three Fiber)
```jsx
<Canvas id="canvas" camera={{ position: [0, 2, 5], fov: 50, near: 0.1, far: 100 }}>
  <StudioLights />
  <ModelSwitcher scale={isMobile ? 0.05 : 0.08} isMobile={isMobile} />
</Canvas>
```
- Eixos: **X** = esquerda/direita, **Y** = cima/baixo, **Z** = distância da câmera. Brincar com os valores é o jeito de aprender
- `isMobile = useMediaQuery({ query: '(max-width: 1024px)' })` (tablet também conta como "mobile"); escala menor nesses casos
- Tudo que vai dentro do `<Canvas>` é `mesh`/`group`/componente R3F, **não `div`**

### Converter o GLB em componente React
```bash
cd public/models
npx gltfjsx macbook-14.glb -T      # -T = transform/otimiza (flatten); gera macbook-14-transformed.glb + .jsx
```
- Mover o `.jsx` para `components/models/`, renomear a função (`MacBookModel14`) e `export default`
- Trocar o caminho do `useGLTF` e do `useGLTF.preload` para `/models/macbook-14-transformed.glb`
- A **tela** é uma das malhas (no exemplo, a penúltima, "mesh 123"); descobre-se qual é testando. Nela entra `<meshBasicMaterial map={texture} />` com `useTexture('/screen.png')`
- **Cor correta da textura da tela:** `texture.colorSpace = SRGBColorSpace; texture.needsUpdate = true;` (sem isso a tela fica lavada/escura)
- **Não** passe `material` no mesh pai e também no filho: o filho pode não sobrescrever. Deixe só o `<meshBasicMaterial>` como filho

### Iluminação estilo estúdio da Apple (StudioLights)
```jsx
<group name="lights">
  <Environment resolution={256}>              {/* reflexos sutis em metal/vidro */}
    <group>
      <Lightformer form="rect" intensity={10} position={[-10, 5, -5]} scale={10} rotation-y={Math.PI / 2} />
      <Lightformer form="rect" intensity={10} position={[10, 0, 1]}  scale={10} rotation-y={Math.PI / 2} />
    </group>
  </Environment>
  <spotLight position={[-2, 10, 5]} angle={0.15} decay={0} intensity={Math.PI * 0.2} />
  <spotLight position={[0, -25, 10]} angle={0.15} decay={0} intensity={Math.PI * 0.2} />
  <spotLight position={[0, 15, 5]}   angle={0.15} decay={0.1} intensity={Math.PI * 3} />
</group>
```
- **Lightformer = softbox**: ilumina as bordas do produto sem sombra dura. Valores aproximados da fala; ajuste olhando o resultado
- Sem luz, o modelo fica escuro. Com `Environment` + softboxes + 3 spots (topo, base, laterais), ele ganha o look de estúdio

### Troca 14" / 16" com animação (ModelSwitcher)
```jsx
const SCALE_LARGE = [0.08, 0.05]; // desktop, mobile
const showLarge = SCALE_LARGE.includes(scale);   // use constantes, não === com float solto
<PresentationControls snap speed={1} zoom={1} polar={[-Math.PI, Math.PI]}
  azimuth={[-Infinity, Infinity]} config={{ mass: 1, tension: 0, friction: 26 }}>
  <group ref={largeRef}><MacBookModel16 scale={isMobile ? 0.05 : 0.08} /></group>
</PresentationControls>
// idem para o 14" (0.03 mobile / 0.06 desktop), em outro group com ref
```
- **`PresentationControls` com `snap`:** o usuário gira o modelo e ele **volta sozinho** à posição frontal (física: massa/tensão/atrito)
- Limites: `polar` = rotação vertical; `azimuth` = horizontal (infinito = pode girar à vontade)
- Funções auxiliares com `ANIMATION_DURATION = 1` e `OFFSET_DISTANCE = 5`:
  - `fadeMeshes(group, opacity)`: percorre `group.traverse`, marca `material.transparent = true` e anima `opacity` com `gsap.to`
  - `moveGroup(group, x)`: `gsap.to(group.position, { x, duration })`
- `useGSAP(() => {...}, [scale])`: se mostra o grande, o pequeno sai para `-OFFSET_DISTANCE` com fade 0 e o grande entra em `0` com fade 1; e o inverso para o pequeno

### Trocar a cor só das partes externas
```jsx
const color = useMacBookStore((s) => s.color);
useEffect(() => {
  scene.traverse((child) => {
    if (child.isMesh && !noChangeParts.includes(child.name)) child.material.color = new Color(color);
  });
}, [color, scene]);          // scene entra nas dependências
```
`noChangeParts` (em `constants`) lista, pelo nome, as malhas que **não** devem mudar (tela, teclado, partes internas). Foi preenchida inspecionando cada malha. Atenção: materiais do GLB são compartilhados; sem clonar, a troca pode "vazar" para partes excluídas (a revisão de código sugeriu clonar, mas o autor recusou porque quebrava a troca de cor; teste antes de aplicar).

### Showcase: vídeo com máscara que cresce no scroll (só desktop)
```jsx
useGSAP(() => {
  if (isTablet) return;      // no tablet/mobile a máscara já fica por cima, sem scrub
  const tl = gsap.timeline({
    scrollTrigger: { trigger: '#showcase', start: 'top top', end: 'bottom top', scrub: true, pin: true },
  });
  tl.to('.mask img', { transform: 'scale(1.1)' })
    .to('.content', { opacity: 1, y: 0, ease: 'power1.in' });
}, [isTablet]);
```
- Estrutura: `<section id="showcase"><div class="media"><video loop muted autoPlay playsInline/> <div class="mask"><img src="/mask-logo.svg"/></div></div><div class="content">…</div></section>`
- **Máscara = SVG** por cima do vídeo (fácil de sobrepor). Conteúdo começa com `opacity: 0` no CSS e aparece no fim da timeline
- Efeito: o vídeo (um jogo rodando) vira "janela" e a legenda revela o chip. Texto: "Rocket chip. It's super fast", "Introducing M4…", "up to 4x faster pro rendering", "up to 1.5x faster CPU"

### Performance: ícones que se afastam, revelando o MacBook (desktop)
```jsx
const tl = gsap.timeline({
  defaults: { ease: 'power1.inOut', duration: 2, overwrite: 'auto' },
  scrollTrigger: { trigger: sectionRef.current, start: 'top bottom', end: 'center center', scrub: 1, invalidateOnRefresh: true },
});
performanceImgPositions.forEach((p) => {
  if (p.id === 'p5') return;                       // p5 = o MacBook, fica parado no centro
  const vars = {};
  if (p.left)   vars.left   = `${p.left}%`;
  if (p.right)  vars.right  = `${p.right}%`;
  if (p.bottom) vars.bottom = `${p.bottom}%`;
  if (p.transform) vars.transform = p.transform;
  tl.to(`.${p.id}`, { ...vars, autoAlpha: 1 }, 0);
});
// texto: fromTo({opacity:0, y:10}, {opacity:1, y:0, ease:'power2.out'}) com trigger '.content p', start 'top bottom', end 'top center', scrub: true
// useGSAP(fn, { scope: sectionRef, dependencies: [isMobile] })  → só desktop roda a timeline de imagens
```
- As imagens partem **perto do MacBook** (sem offset/opacity baixa) e a timeline as manda para as posições finais da `constants`
- `end: 'center center'`: a animação termina quando o centro da seção encosta no centro da viewport, então o MacBook fica limpo e o texto aparece embaixo
- No mobile só o texto anima. Para um círculo de apps mais preciso, guarde posições separadas por breakpoint (desktop/tablet/mobile) em `constants`

### Features: MacBook que gira enquanto a tela troca de vídeo
```jsx
// 1) Pré-carregar os vídeos (elemento em memória, fora do DOM)
useEffect(() => {
  featureSequence.forEach(({ videoPath }) => {
    const v = Object.assign(document.createElement('video'), {
      src: videoPath, muted: true, playsInline: true, preload: 'auto', crossOrigin: 'anonymous',
    });
    v.load();
  });
}, []);

// 2) Duas timelines no mesmo trigger
useGSAP(() => {
  const modelTl = gsap.timeline({
    scrollTrigger: { trigger: '#f-canvas', start: 'top top', end: 'bottom top', scrub: 1, pin: true },
  });
  const contentTl = gsap.timeline({
    scrollTrigger: { trigger: '#f-canvas', start: 'top center', end: 'bottom top', scrub: 1 },   // sem pin
  });
  if (groupRef.current) modelTl.to(groupRef.current.rotation, { y: Math.PI * 2, ease: 'power1.inOut' });
  contentTl
    .call(() => setTexture('/videos/feature-1.mp4'))
    .to('.box1', { opacity: 1, y: 0, delay: 1 })
    .call(() => setTexture('/videos/feature-2.mp4')).to('.box2', { opacity: 1, y: 0 })
    // … repete para as features 3, 4 e 5
}, []);
```
- **Modelo na tela:** `useVideoTexture(texture)` (drei) no lugar de `useTexture`; o `MacBookModel` lê `texture` do store e usa `<meshBasicMaterial map={screen} />`
- `<Suspense fallback={<Html><h1 className="text-white text-3xl uppercase">Loading...</h1></Html>}>`: `Html` do drei permite HTML dentro do canvas
- Cards: `div.absolute.inset-0` com `features.map` e classe `clsx('box', `box${i+1}`, feature.styles)`; cada card nasce com `opacity: 0` e posição própria (cima-esquerda, cima-direita, meio, base). Cada um tem ícone + título em branco + texto
- Features do exemplo: e-mail com IA (resumir/rascunhar), gerar/editar imagens, resumir artigos, AirDrop, etc.
- **Limitação:** na primeira rolagem aparece um *loading* ao trocar a textura de vídeo mesmo com pré-carga. Usando **imagens** em vez de vídeo some

### Highlights: grid bento (masonry) com entrada escalonada
```jsx
useGSAP(() => {
  gsap.to(['.left-column', '.right-column'], {
    scrollTrigger: { trigger: '#highlights', start: isMobile ? 'bottom bottom' : 'top center' },
    y: 0, opacity: 1, stagger: 0.5, duration: 1, ease: 'power1.inOut',
  });
}, []);
```
- 4 cards: "Fly through demanding tasks up to 9.8x faster", "Stunning liquid HDR display", "Built for Apple Intelligence" (classe `apple-gradient` com borda em degradê), "Up to 14 hours more battery life (up to 24 total)" (`green-gradient` no destaque)
- Os cards partem de `opacity: 0` no CSS, e só o GSAP os mostra (usa `gsap.to`, sem `from`)
- Em mobile vira lista vertical; no desktop, `masonry` em colunas

### Footer
`<footer>` semântico: linha de aviso + logo, `<hr/>`, copyright e `ul` de links vindos de `footerLinks`. O autor lembra que o topo/rodapé existem para **dar os links finais de compra**, aquilo que a LP animada não mostra.

### Deploy
```bash
npm run build           # gera /dist (build de produção)
# upload do CONTEÚDO de /dist para public_html da hospedagem (apaga o index.php padrão) → site no ar com HTTPS
```
Alternativas equivalentes: Netlify (3.3) ou qualquer hospedagem estática.

### Fluxo de qualidade (git + revisão de código)
- Repositório no GitHub **desde o início**; commit por seção (`implement hero section`, `implement 3D product viewer section`…). Commite **da raiz** do projeto (um `git add .` dentro de `models/` já gerou push errado)
- Branches por feature (`showcase`, `finalize-landing-page`) + Pull Request, nunca direto na `main`
- Revisão automática (CLI/PR) pegou: comparação de float com `===`, dependência faltando no `useEffect` (`scene`), typo em cor, `alt` ausente, `key` faltando, `<footer>` não semântico, wrapper duplicado, `colorSpace` da textura. **Avalie cada sugestão**: algumas quebravam a troca de cor
- Um agente de IA no IDE gerou a primeira versão da animação do Performance a partir de um prompt descrevendo: texto fade+slide, timeline scrubada só no desktop, posições finais vindas de `constants`, `useGSAP` com `scope`. Chegou perto; o ajuste fino ("toque humano") foi manual

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **Vídeo para o que é pré-renderizado, 3D para o que é interativo** | Hero = vídeo; viewer e features = modelo 3D com `gltfjsx` |
| **Estado global para controles** | Zustand guarda cor/escala/textura; UI e canvas só leem e escrevem |
| **Luz faz o look premium** | `Environment` + `Lightformer` (softbox) + 3 `spotLight`s dão o aspecto de estúdio |
| **Snap-back nos controles** | `PresentationControls snap`: o usuário explora, o produto volta ao ângulo de venda |
| **Troca de variante com slide + fade** | 2 groups com refs; o que sai vai para `-5` com fade 0, o que entra vai para `0` com fade 1 |
| **Scrub = scroll é a timeline** | `scrub: true/1`; `pin: true` só onde a cena precisa ficar parada |
| **Duas timelines no mesmo trigger** | Uma pinada (gira o modelo) e outra sem pin (troca vídeo e cards) |
| **Pré-carregar mídia da cena** | `document.createElement('video')` + `preload="auto"` + `load()` |
| **Desktop = cena completa; mobile = versão simples** | `useMediaQuery(max-width:1024)` + `if (isMobile) return` dentro do `useGSAP` |
| **Mascarar com SVG** | Máscara sobre vídeo que cresce (`scale 1.1`) revela o conteúdo |
| **Elementos nascem `opacity:0` no CSS** | `gsap.to` só revela; evita flash de conteúdo |
| **Animação rápida** | Micro-animações curtas; `playbackRate 2` no vídeo de abertura |
| **Mostrar o preço e o CTA no hero** | "Buy" + "from $X or $Y/mo": a oferta já na primeira dobra |
| **Dados fora do JSX** | `constants` para links, posições e features: layout limpo e fácil de trocar na reconstrução |
| **Acessibilidade junto** | `alt` descritivo, `key` nos mapas, `<header>/<footer>` semânticos |

### Quando usar na landing page rebuilder
- Produto físico/tecnológico com **variantes** (cor, tamanho) para o usuário experimentar antes de comprar
- LP alto ticket/lançamento que precisa de sequência de **cenas narrativas**: abertura → explorar → prova de performance → features → bento → CTA
- **Custo:** é um app React/Vite, mais pesado que a LP estática padrão da skill. Para HTML puro, aproveite só os padrões: máscara + scrub (GSAP via CDN), bento com entrada escalonada, preço no hero. O viewer 3D e o carrossel de features só valem a pena com modelo GLB e orçamento de peso (GLB otimizado, vídeos comprimidos, fallback em imagem no mobile)

---

**Fonte**: *"Master Creative Frontend in 2 Hours with React, Three.js & GSAP" — DEeaT6FxEws (EN)* — 1 transcrição (auto-gerada), ~123KB lida por inteiro. Treinado só pela transcrição (sem frames). Valores de posição/intensidade da iluminação, nomes de arquivos e trechos de código são reconstruídos da fala do autor: confira no repositório/kit do autor se precisar de fidelidade exata. Trechos de patrocinadores (hospedagem, ferramenta de revisão de código, IDE) foram omitidos.

---

## 3.11 Hero 3D Cinematográfico com Claude Code: Imagem → GLB → Prompt de Cena → Som → Testes com IA
*Fonte: "How to Built a Cinematic 3D Website with Claude Code & Three.js" — uQ_nqJSrZ_s (MiladiCode, legenda automática em PT, 14m04s)*

> Fluxo ponta a ponta de um site de visualização arquitetônica ("Forma Studio"): hero 3D com **5 movimentos de câmera guiados pelo scroll**, parallax pelo cursor, efeito de "inspeção" no hover, seções com revelação por scroll, **música/efeitos sonoros** e, no fim, **bateria de testes automatizados** com agente. Complementa a 3.9 (GLB + Three.js) com a parte de **prompt de cena, assets por MCP, som e QA**.

### Pipeline
**1. Referência visual**
- Inspiração em **Awwwards** ou **Pinterest**. No exemplo: um edifício asiático tradicional, que vira o ambiente 3D do hero
- Alternativa a gerar: baixar um modelo pronto (ex.: **Sketchfab**). O autor não achou o visual e gerou o dele
- Abra uma **pasta de projeto nova** no Claude Code (qualquer IDE/agente serve; o processo é o mesmo)

**2. Isolar o objeto (gerador de imagem)**
- Suba a referência e peça: *"extraia este edifício tradicional, mantenha o edifício inteiro visível e apague todos os outros elementos e o fundo"*
- Escolha modelo, proporção e resolução; gere. O resultado é o objeto isolado e em alta qualidade
- Ferramenta usada (a legenda grafa "Hexfield", que pelo contexto parece ser um gerador de imagem/vídeo/áudio com MCP e CLI): é a mesma que depois gera imagens, vídeos, efeitos sonoros e música dentro do agente

**3. Imagem → modelo 3D (GLB)**
- Gerador de 3D por imagem (a legenda grafa "Trepo"; pelo contexto, um serviço de imagem-para-3D com opção de topologia limpa). Teste é grátis, **exportar exige assinatura**
- Opções: *melhor qualidade* vs. **topologia limpa** (escolhida) → Gerar → botão **Texture** → exportar em **GLB**
- Mova o `.glb` para a **pasta do projeto**, para o agente poder abri-lo

**4. Prompt 1: hero (um único prompt grande)**
O autor entrega o prompt completo na descrição; estrutura, pelo que descreve:
```
Build ONLY an interactive, cinematic 3D hero for [MARCA], a premium [SEGMENTO] studio.
Find the building GLB in the project folder; preserve its architecture,
materials and the existing snow. Use Three.js / Blender / suitable tools,
and take creative liberties on finishing details.

3D environment: water with reflections, falling snow, lighting, overall atmosphere.
Camera: 5 scroll-triggered camera transitions (one full camera move per scroll
gesture, each showing the building from a different angle, with the title and
supporting info updating). Smooth cursor-driven camera parallax.
Hover: interactive "inspection" effect on the building revealing part of the structure.
UI: expressive typography, specific words in italic + accent color, refined wordmark,
animated nav hover states, a translucent "views" panel across all 5 stages.
Make the hero responsive across screen sizes.
```
- **Modelo mais forte + esforço máximo** (o autor usa o modelo de topo do Claude Code com *effort = max*, por ser tarefa exigente)
- O agente quebra em ~7 etapas: inspecionar a pasta e o GLB (geometria/materiais), configurar Three.js, construir cena, UI, animações, efeitos finais. Entrega em poucos minutos

**5. Prompt 2: seções restantes + rodapé + som**
- **Nova referência em vídeo:** grave a tela de um site de referência rolando (o autor achou em um showcase de sites premiados). Pontos que gostou: a imagem arquitetônica **se revela progressivamente** e o desenho da planta **aparece camada por camada** no scroll
- **Conectar o gerador de assets ao agente (MCP/CLI):** painel → seção MCP → copiar o *prompt de configuração* → colar no Claude Code. Ele instala a CLI globalmente, pede login e autorização do dispositivo; depois confirma "pronto para usar". Use esforço baixo nessa etapa
- Anexe a gravação e envie o prompt 2:
```
Extend the current [MARCA] site with two distinct sections and a polished footer.
Preserve the finished hero and its five camera stages.
Analyze the attached recording for its animation techniques, especially the
top-down architectural reveal and the floor plan that assembles progressively on scroll.
Create ORIGINAL compositions and assets that fit our winter atmosphere, navy palette,
icy-cyan accents, warm architectural materials and editorial typography.
[descrição das 2 seções: estrutura, atmosfera, design]
[geração de assets via MCP] [som e interações] [rodapé] [verificações finais]
```
- Esforço **alto** nessa etapa

**6. Resultado**
- Música de fundo atmosférica, **sons sutis de hover** e **som de transição** entre os 5 estágios da câmera
- Seção 1: "atmosfera estruturada", título grande + revelação arquitetônica guiada por scroll
- Seção 2: sequência de scroll em que camadas do desenho arquitetônico surgem com descrições e SFX
- Rodapé simples para fechar

### QA com agente: testes automatizados antes de lançar
Ferramenta usada: **TestSprite** (plataforma de testes por IA com plano grátis, MCP e CLI; patrocinadora do vídeo, e a legenda grafa "Test Sprite/TestRrite"). Fluxo:
1. **Instalar a CLI** e **configurar** (escolher a ferramenta de IA = Claude Code; **criar uma API key** no painel e colar no terminal)
2. **Prompt ao agente:** `Use the TestSprite CLI to test this project and fix what fails. Please run 20 front-end tests.` (esforço médio)
3. O agente: verifica a CLI → cria o projeto de teste + 20 testes de front-end → executa → inspeciona falhas → corrige → **reexecuta** só os afetados
4. No painel: gravação da sessão do navegador de cada teste, erro reportado, explicação da falha, **prompt de correção sugerido**, código do teste gerado
- Resultado do vídeo: começou com **11 falhas, 3 aprovados, 1 bloqueado**; foi para 10 → 6 → 5 → 3 → 2 → **0 falhas, 20/20 aprovados**
- Exemplo de falha: o botão "Explorar a estrutura" clicava e a resposta esperada não aparecia; exemplo de aprovado: linha de copyright do rodapé
- Extras: **GitHub Action** (roda testes em push/PR e posta o resultado no PR), **Fontes** (anexar requisitos/specs ou deixar o agente explorar o site), **Insights** (taxa de aprovação, problemas abertos, regressões)
- Alternativa: se o site já está no ar, dá para só informar a URL e escolher teste de UI (front-end) ou de API (back-end)

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **Comece de uma referência visual** | Awwwards/Pinterest; um bom ponto de partida vale mais que prompt genérico |
| **Isolar o objeto antes de modelar** | "Extraia só o objeto, apague o fundo" dá ao gerador 3D uma entrada limpa |
| **Topologia limpa para web** | Malha leve e limpa, exportada em GLB e já texturizada |
| **Um prompt completo, não vários pequenos** | Propósito + ambiente + câmera + interação + UI + responsivo no mesmo prompt |
| **Preservar o que já existe** | "Preserve o hero e os 5 estágios" evita regressão ao estender o site |
| **Câmera narrada pelo scroll** | 1 gesto = 1 movimento de câmera completo; título e info atualizam junto |
| **Parallax pelo cursor + hover de inspeção** | A cena responde ao mouse, o que dá sensação de produto "vivo" |
| **Peça composições ORIGINAIS a partir de referência em vídeo** | O agente analisa a técnica (revelação por camadas) e recria com a identidade da marca |
| **Som como camada de acabamento** | Música ambiente + SFX de hover e de transição; combinam com o clima visual |
| **Agente com acesso direto aos geradores (MCP/CLI)** | Imagens, vídeo, SFX e música gerados dentro do fluxo, sem exportar e importar à mão |
| **Esforço do modelo por etapa** | Máximo na cena 3D; alto na extensão; baixo na configuração; médio nos testes |
| **Testar antes de publicar** | Visual bonito pode esconder interação quebrada; 20 testes de front-end + correção automática |
| **Fechar o ciclo falha → correção → reteste** | Agente lê o relatório, corrige e reexecuta só o que mudou |

### Quando usar na landing page rebuilder
- Marcas de **alto valor percebido** (arquitetura, imobiliário de luxo, hotelaria, produtos premium) em que o clima visual vende
- Quando o cliente fornece **uma foto/objeto** e quer um hero cinematográfico: siga imagem isolada → GLB → prompt único
- **Sempre** inclua o passo de QA (testes de interação + responsivo) antes de entregar uma LP com 3D/scroll complexo
- Cuidados: peso do GLB e dos áudios (autoplay de som é bloqueado pelo navegador: comece mudo/com botão de som), fallback em imagem no mobile, e `prefers-reduced-motion`

---

**Fonte**: *"How to Built a Cinematic 3D Website with Claude Code & Three.js" — uQ_nqJSrZ_s (PT)* — 1 transcrição (auto-gerada), ~10KB. Treinado só pela transcrição (sem frames). Os prompts completos ficam na descrição do vídeo, por isso os blocos acima são reconstruídos pela fala do autor. Nomes de ferramentas aparecem distorcidos na legenda; foram identificados pelo contexto e marcados como tal.

---

## 3.12 Skill "ScrollCraft": Entrevista → Jornada de Scroll → Assets por IA → Verificação → Iteração
*Fonte: "I Built The Ultimate Claude Website Design Skill (steal this)" — QUI6Ug4cHnE (Nate Herk | AI Automation, EN, legenda automática, 16m45s)*

> Não é um tutorial de código e sim um **método**: como uma skill do Claude transforma um site comum em um site de **scroll interativo** sem cair em "AI slop" nem em template. É o modelo mais próximo do que a landing-page-rebuilder faz (receber um site existente, manter copy/branding e reconstruir mais premium). O conteúdo da skill do autor **não foi exibido** no vídeo (fica na comunidade dele); abaixo está só o comportamento observado.

### A ideia central
- **O scroll tem que corresponder a algo que acontece na página** (números subindo, mapa se preenchendo, imagens trocando, fontes "destravando"). O usuário controla: pode ir e voltar
- Funciona como **conteúdo de formato curto**: se não prender logo, o visitante sai. O scroll vira o gancho que faz querer ver o que vem depois
- A skill **sempre procura oportunidades** de tornar o scroll interativo e também carrega regras de design (espaçamento, tipografia, "taste")
- **Não é um template.** Cada site sai diferente conforme a entrevista (tipo de site, sensação desejada, jornada do usuário)

### Fluxo observado
1. **Ponto de partida:** o site atual, os assets de marca existentes e builds anteriores. A instrução inicial é curta: *"olhe meu site, use esta skill e transforme-o"*, com a vibe desejada (ex.: "premium, confiável, editorial, não um mundo de assets de IA voando")
2. **Entrevista** (parte mais importante da skill). Perguntas vistas no vídeo:
   - **Qual é a jornada de scroll?** O que o visitante vê primeiro e em que ordem? (ex.: abrir com "recibos"/estatísticas, depois a história do fundador, depois os bastidores)
   - **No que o visitante precisa acreditar no fim?** Uma frase, não uma lista de features
   - **Que assets reais você tem?** Isso decide quanto será gerado e quanto será tratado a partir do que já existe
   - **Onde a página deve ser calma e onde intensa?**
   - **Qual é o "movimento-assinatura"** que nenhum outro site tem? (no exemplo: *"toda afirmação tem um recibo; nada na página é afirmado sem fonte"*)
   - Cada pergunta traz uma **recomendação** da skill; dá para aceitar ou responder livremente
3. **Geração de assets por IA** (para quem não tem material): a skill usa um **hub de modelos de imagem/vídeo** (gateway estilo "OpenRouter de imagem e vídeo"), com a **API key nas variáveis de ambiente do projeto**. Ela gera imagens, **transforma imagens em vídeos** e **costura os vídeos** conforme precisar. Estilo pedido no exemplo: figuras *low-poly geométricas minimalistas* na paleta da marca, para cenas de certificação, eventos e conquistas
4. **Construção** (~30 minutos no exemplo, com a tela mostrando o progresso)
5. **Verificação automática:** o agente rola a página, **tira screenshots/keyframes e os inspeciona** ("a parte que o harness não consegue julgar") para achar problemas antes de entregar. Por isso o primeiro resultado já vem melhor
6. **Feedback humano em rodadas:** gosto/não gosto por seção, e o agente aplica

### O que o resultado trouxe (exemplo de comunidade de IA)
- **Dados ao vivo:** puxou números atuais (ex.: contagem de membros) do site de origem, em vez de inventar
- **Lateral "Fontes":** contador "fontes 0/9 → 6/9" que **destrava conforme o scroll avança**. É a materialização do "toda afirmação tem recibo"
- **Seção "Reach":** o mapa vai sendo tomado por pontos azuis e conexões enquanto os números sobem (membros crescendo)
- **Troca de tema** claro → escuro ao entrar numa seção de crescimento
- **"Exhibits" A–F:** prova social em formato de dossiê (chamada ao vivo, depoimentos reais, leaderboards, sala de aula), com **scroll horizontal**
- **Hero tipo capa de revista** (versão 2), cards com cor dinâmica no hover, texto que "digita" ao entrar, rostos entrando um a um
- O agente **achou por conta própria** screenshots de leaderboard que não estavam no site original. Conferir a legenda de cada imagem é obrigatório (uma estava com o evento errado)

### Rodada de feedback (como o autor deu, e como o agente respondeu)
Feedback concreto e por seção, que serve de modelo para a nossa etapa de revisão:
| Problema | Pedido |
|----------|--------|
| Hero "bland", sem profundidade e sem cara premium | Dar profundidade; hero é onde se prende a audiência |
| Animação do globo/mapa rápida demais | **Desacelerar bastante** para dar tempo de entender |
| Seções "bland" | Mais elementos que deem sensação premium (founder sem animação nenhuma → scroll animation) |
| Animação da certificação curta | Alongar e **exagerar** |
| Link errado do CTA | Usar o **link real** do site principal (lista de espera) |
| Seção que não agrada ("Register") | **Remover** |
| Imagem sem animação | Texto "digitado", revelação da imagem |
- O agente também reescreveu cópia para ficar específica à oferta (cohort) e aplicou o link certo. Regerou com efeito de máquina de escrever

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **Scroll = gancho** | Todo trecho deve ter algo que "acontece" quando o usuário rola; ele controla o ritmo e pode voltar |
| **Entrevista antes de construir** | Jornada, crença final, assets disponíveis, calma × intensidade, movimento-assinatura |
| **Uma frase de crença final** | "No que o visitante deve acreditar ao chegar no fim?" ancora todo o design |
| **Movimento-assinatura** | Um único mecanismo diferenciador (ex.: "toda afirmação com recibo") em vez de efeitos soltos |
| **Manter copy, marca e sensação; subir o nível de interação** | Transformar o site atual, não trocar a identidade |
| **Sem template** | Estilo vem das emoções, da jornada e dos objetivos descritos; não de uma pasta de modelos |
| **Instruir com emoção** | Descrever o que o visitante deve **sentir** em cada trecho rende melhor que listar efeitos |
| **Dados reais, não inventados** | Buscar números atuais e links reais no site de origem |
| **Assets: usar os reais, gerar o que falta** | Estilo gerado coerente (low-poly) e na paleta; imagem → vídeo → costura |
| **Verificar sozinho** | Screenshots/keyframes da página rolando, inspecionados pelo próprio agente antes da entrega |
| **Cuidar do ritmo** | O defeito mais comum de animação por scroll é velocidade: se não dá para ler, desacelere |
| **Revisão por seção, com pedidos concretos** | "Hero sem profundidade", "mais lento", "remover X", "usar este link" |
| **Remover o que não converte** | Cortar seções que não ajudam (ex.: formulário de registro redundante) |

### Como aplicar na landing page rebuilder
- A **Fase 1 (análise)** deve terminar com uma **mini-entrevista** (jornada, crença final, assets reais, onde calmo/intenso, movimento-assinatura) quando o usuário não tiver direção, sempre oferecendo uma recomendação por pergunta
- Conserve **copy, marca e provas** do site de origem; o ganho vem da **estrutura de scroll** e do acabamento
- Defina **o que acontece no scroll** em cada seção antes de escolher efeitos (ver 3.4 a 3.7 para as técnicas)
- Inclua uma **etapa de verificação visual** (screenshots da página rolando, em desktop e mobile) antes de entregar, e a de **testes de interação** da 3.11
- Faça a **rodada de feedback** no formato da tabela acima e aplique em lote

---

**Fonte**: *"I Built The Ultimate Claude Website Design Skill (steal this)" — QUI6Ug4cHnE (EN)* — 1 transcrição (auto-gerada), ~14KB. Treinado só pela transcrição (sem frames). A skill "ScrollCraft" em si é distribuída pelo autor numa comunidade e **não foi mostrada por dentro**; as perguntas da entrevista e o comportamento descritos vêm das telas narradas. O nome do hub de assets não é legível na legenda e por isso não foi registrado.

---

## 3.13 Explainer 3D de Interface em Vidro (After Effects): Cards que Reagem ao Ponteiro + Texto Animado no Hover
*Fonte: "Stunning 3D Glass UI Explainer with Interactive Text - After Effects Tutorial" — qobkYjVL8Og (Stephan Zammit, EN, legenda automática, 35m37s)*

> **Atenção ao escopo:** é um tutorial de **vídeo/motion graphics** (After Effects), não de código web. Serve à skill de duas formas: (1) como **receita para produzir o vídeo-asset** de hero/explainer que entra na LP; (2) como **fonte de princípios** que traduzimos para CSS/JS (vidro, proximidade do ponteiro, escalonamento, easing). A tradução para web (seção final) é nossa; o autor não mostra código web.

### Visão geral do que é construído
Uma cena de **interface em vidro 3D**: um painel de vidro com 5 cards que sobem em escalonado, câmera que passa da vista frontal para uma vista lateral que revela o 3D, e **cards que se aproximam e acendem conforme o ponteiro passa por cima, com o texto interno animando junto**. O autor mostra só 1 das 4 cenas do vídeo final (a cena 3).

### Fase 0: Planejamento (storyboard + paleta)
Ferramenta de quadros de projeto (a legenda cita "Milanote", patrocinadora do vídeo): 4 cartões-base: **informações gerais**, **linha narrativa**, **inspirações**, **assets** (ex.: o documento com a expressão usada depois) e **escopo e custo** (útil com cliente, para controlar tempo).
1. **Storyboard rascunho** (qualquer pessoa pode fazer, mesmo sem saber desenhar): texto → botão → close do botão → clique → cards surgem com mudança de direção da câmera (de lado para revelar o layout 3D) → clique em um card leva ao site
2. **Referência de estilo:** quadro de imagens de **vidro** (o visual desejado)
3. **Storyboard de alta fidelidade** (Illustrator/Figma), compartilhado com o cliente para aprovação antes de animar. Mostra **mudança de cor** (do tom frio de inverno para um pôr do sol vibrante ao clicar em "start")
4. **Paleta a partir de fotos reais:** use **fotos da mesma cena em horários/climas diferentes**, clique numa cor para duplicar o cartão (Alt) e pegue o tom com conta-gotas. Como saem de fotos de natureza, as cores combinam entre si. Resultado: pares de cores "frio → quente" que casam

### Fase 1: Cena base (composição 1920×1080 "scene three")
- **Fundo:** sólido com efeito *Gradient Ramp* usando 2 cores da paleta
- **Ondulações:** retângulos com **cantos 100% arredondados**, só contorno (branco, largura ~4), opacidades 10% → 60% em **6 camadas concêntricas** (duplicar, diminuir o tamanho, subir a opacidade)
- **Grid sutil:** efeito *Grid*, borda 1, opacidade ~20%

### Fase 2: Vidro 3D realista
1. **Painel de vidro:** retângulo ~840×920, arredondamento ~60, cor da paleta → camada 3D com o **renderizador 3D avançado**. Dica de fluidez: nas opções de render, baixar *quality* e *smoothness* para 1 durante a edição e **voltar ao alto na exportação**
2. **Material:** brilho especular **90%**, metal **80%**. **Geometria:** bevel *convex*, bevel depth 1, extrusão 5
3. **Câmeras:** frontal + **câmera lateral filha de um null "side camera animator"** (rotaciona o null para animar a mudança de ângulo). Lente 20 mm
4. **Luzes:** várias *point lights* (raio ~500, falloff ~2000) **posicionadas só para pegar as bordas** (cima, baixo, laterais, ajustando para evitar reflexo indesejado) → parece vidro
5. **Transparência:** preenchimento do painel em **30%**
6. **Desfoque do fundo (backdrop blur):** duplicar o painel ("background glass blur"), opacidade 100%, efeito *Fast Box Blur* (~6) com a **chave de ajuste (adjustment layer) ligada**, posicionado logo **abaixo** do vidro
7. **Borda diferente do miolo:** *stroke* de 0,5, opacidade 50%, cor da paleta, o que dá o aspecto realista de aresta de vidro

### Fase 3: Cards e animação de entrada
- Duplicar painel + blur → "card one" / "card blur one" (≈765×140, arredondamento 20). **Parentear** o blur ao card e a camada de texto ao card; os cards ao painel
- **5 cards** empilhados; **escalonar a entrada** (card 2 = +2 frames, 3 = +4, 4 = +6, 5 = +8)
- Cada card sai de perto da câmera (posição Z ≈ 1400) até o repouso. **Easing: começa rápido e termina lento** (editor de gráfico, puxar a alça final)
- **Luz ambiente (~50%)** para clarear os cards no início; trocar a cor dos cards por um tom diferente do fundo (senão somem)
- **Painel sobe** (~2 s) depois que os cards se assentam; a câmera muda da frente para a lateral nesse momento

### Fase 4: Interação por ponteiro (o "wow" da cena)
- Um **null 3D "Effector"** representa o ponteiro. Cada card é um *affected layer*: **quanto mais perto do effector, mais ele é puxado** (posição) e **muda de cor** (de azul para branco, ajustando o "color from/to")
- Usado um **preset pago** de mograph (versão "world" porque os cards têm pais); o autor indica tutorial para fazer sem o preset
- **Texto reage ao mesmo effector:** composição de texto com 2 animações com marcadores:
  - 0 → 1 s: **revelação** do texto com *track matte* (gradiente linear branco→rosa com opacidade 0→100%, a luz "varre" o texto e a camada começa a 20% para ficar apagada)
  - ~4 s → 6 s: **"selection animation"** (texto acende) + círculo que **cresce de 0 a 100%** e se preenche
  - Na cena principal, cada camada de texto usa **Time Remap** controlado pela proximidade do effector (propriedade especial de 4 → 6 s). Se o layer for composição, **copiar o anchor point (960, 180, 0)** para o expression, ou não responde
- **Ponteiro 3D** renderizado à parte e colocado por cima: é pai do effector, mas **uma expressão converte a posição 3D em 2D** (para não ser distorcido pelo ambiente 3D); recebe *Tint* branco (~65%) + cópia em modo *Screen* para brilhar
- **Acabamento:** camada de ajuste com **Curves** (mais contraste) e exportar com a qualidade alta

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **Planejar antes de animar** | Storyboard simples → de alta fidelidade → aprovação do cliente → animação |
| **Paleta de fotos reais** | Mesma cena em dois climas dá pares de cores coesos (ex.: gelo → pôr do sol) |
| **Vidro realista = luz só nas bordas + miolo translúcido + desfoque do fundo + borda de cor diferente** | Receita do material |
| **Easing: sai rápido, chega devagar** | Todas as entradas |
| **Escalonar a entrada** | 2 frames entre cards (≈ 2 a 8 frames) em vez de tudo de uma vez |
| **Proximidade do ponteiro dirige 3 propriedades** | Posição (puxa), cor (acende) e texto (anima) respondem ao mesmo "effector" |
| **Preparar a interação por marcadores** | Intro (0 a 1 s) e hover (4 a 6 s) na mesma composição de texto |
| **Um ponteiro falso convence** | O cursor 3D brilhante em cima da cena vende a sensação de interface real |
| **Camada de ajuste final** | Curves/contraste unificam a cena |

### Tradução para a landing page (nossa interpretação, não do vídeo)
| Efeito do vídeo | Equivalente web |
|-----------------|-----------------|
| Painel de vidro com desfoque do fundo | `backdrop-filter: blur(6–20px)`; fundo `rgba(255,255,255,.08–.3)`; `border: 1px solid rgba(255,255,255,.25)`; gradiente fino nas bordas; sombra interna sutil (ver "Glassmorphism card", seção 2) |
| Luz só nas bordas | `box-shadow: inset 0 1px 0 rgba(255,255,255,.4)` e borda com gradiente (pseudo-elemento com `mask`) |
| Entrada em cascata dos cards | `animation-delay: calc(var(--i) * 80ms)`; easing `cubic-bezier(.16,1,.3,1)` (rápido → lento) |
| Cards puxados pelo ponteiro | JS: `pointermove` calcula a distância ao centro de cada card; `transform: translateZ()/translateY()` e `--glow` proporcionais; `will-change: transform` |
| Cor que acende no hover | variável CSS `--glow` (0→1) em `background`/`color` com `transition` curta |
| Texto que "acende" varrendo | `background-clip:text` com `linear-gradient` animando `background-position` |
| Vista frontal → lateral 3D | `perspective` no pai + `rotateX/rotateY` do container ao entrar na seção (3.4) |
| Vídeo-asset do hero | Exportar do AE em MP4/WebM (poster em imagem, `muted loop playsinline`), com fallback estático e `prefers-reduced-motion` |

### Quando usar na landing page rebuilder
- Seção de **"como funciona"/explainer de produto digital (SaaS, app, infoproduto com plataforma)**: o vídeo de UI em vidro substitui o screenshot estático
- Quando houver **designer/motion** na equipe e orçamento para um asset em vídeo; caso contrário, use a tradução CSS/JS acima
- Planejamento (storyboard + paleta por foto) vale para **qualquer** reconstrução, inclusive sem vídeo

---

**Fonte**: *"Stunning 3D Glass UI Explainer with Interactive Text — After Effects Tutorial" — qobkYjVL8Og (EN)* — 1 transcrição (auto-gerada), ~30KB. Treinado só pela transcrição (sem frames). Valores numéricos (tamanhos, opacidades, frames) vêm da fala do autor. Dependem de preset pago de mograph e de um documento de expressão que o autor compartilha na descrição; as expressões foram reconstruídas pela skill na seção 3.15-B (não são as do autor, e não foram testadas no AE). A tabela de tradução para web é interpretação da skill.

---

## 3.14 Plataforma de IA Completa no Antigravity: Hero Scroll por Frames + Carrossel Duplo + Bento + Seção com Modelo 3D (GLB)
*Fonte: "I Built This Interactive 3D Website With AI (Gemini 3.8 Flash)" — y1pM7bS6IY8 (MiladiCode, EN, legenda automática, 13m03s)*

> Junta, num único projeto, as técnicas que já temos separadas: hero por **sequência de frames** (3.3 e 3.8) + **modelo GLB** (3.9 e 3.11), acrescentando **carrossel de logos em 2 linhas**, **bento grid** e o **ciclo "referência do Pinterest + prompt + screenshot de correção"**. Tudo com um agente (Antigravity), sem escrever código à mão. O autor entrega os prompts na descrição; os blocos abaixo são reconstruídos pela fala.

### Estrutura do site (plataforma de geração de imagem e vídeo por IA, como exemplo)
1. **Hero cinematográfico** com animação guiada pelo scroll (frames)
2. **Carrossel infinito de logos**, 2 linhas em sentidos opostos
3. **Bento grid** de recursos
4. **Seção "3D creator tool"** com **modelo 3D interativo** no centro
5. **Rodapé**

### Fase 1: Assets do hero (primeiro e último frame → vídeo → frames)
1. **Referências:** Dribbble e Pinterest. Escolha **uma imagem para o 1º frame** e **outra para o último**
2. **Preparar as imagens** numa plataforma de IA "tudo em um" (a legenda grafa "RunDiffusion/Runnable"; faz imagem, vídeo e extração de frames):
   - 1ª imagem: *melhorar qualidade e converter para 16:9*
   - 2ª imagem: *alterar o estilo e ajustar as cores para combinar com a 1ª* + 16:9. As duas precisam ter **exatamente as mesmas dimensões**
3. **Imagem → vídeo:** modo *image to video*; **renomeie os arquivos** ("first-frame", "last-frame") antes de subir. O prompt descreve **uma tomada contínua** (movimento, câmera, transições, luz, atmosfera, o que preservar). Se não ficar bom, **troque o modelo** e gere de novo (o autor usou um modelo de vídeo "Seedance" e aprovou)
4. **Vídeo → frames:** pedir ao agente da plataforma para extrair, ou usar o EZgif. Baixar o **ZIP de frames**

### Fase 2: Projeto e hero
1. **Next.js vazio:** copiar o comando de nextjs.org e rodar no terminal do Antigravity **com `./` no fim** (instala na pasta atual)
2. **Hero por referência:** salvar do Pinterest uma imagem de hero que agrade e enviar ao agente com o prompt *"recrie exatamente este design, adaptado à nossa marca/projeto"* (modelo rápido/barato, tipo "Flash")
3. **Ajuste:** remover a imagem central e **todos os efeitos de fundo** (para liberar o fundo à animação de scroll)
4. **Prompt de animação por scroll (um só):** antes de enviar, **edite 3 coisas**:
   - o **número do último frame** (confira no ZIP)
   - o **padrão do nome** dos arquivos (ex.: `frame_0001.jpg`), também na lógica de scroll
   - o **caminho relativo do ZIP/pasta** (ex.: dentro de `public/`, clique direito → copiar caminho relativo)
5. **Legibilidade:** o texto some sobre o fundo animado. Peça ao agente: **título mais forte (bold)** + **text-shadow**; pode refinar o hero no ChatGPT e mandar a imagem refinada como referência ao agente

### Fase 3: Carrossel de logos + bento
**Prompt (estrutura):**
```
Create an infinite logo carousel with TWO rows. Row 1 scrolls continuously right→left;
row 2 scrolls left→right. Below it, create a bento grid section based on the attached
reference image (cards with visuals in a clean modern layout).
```
- **Correções por screenshot:** tire print dos 3 cards com problema e peça: consertar, **remover a caixa ao redor de cada logo** e **logos em preto e branco**

### Fase 4: Seção com modelo 3D
1. **Imagem do objeto limpa:** no ChatGPT, remover fundo, terreno e texto da imagem (no exemplo, um astronauta num ônibus laranja); o autor **recolocou a escada** removida por engano, pois ficava melhor
2. **Imagem → 3D** (gerador de 3D por imagem; a legenda grafa "Trepo"): comparou **"melhor qualidade"** × **"smart mesh" com "generate multi-views"**. O segundo ficou melhor. Clicar em **Texture** e **exportar em GLB**
3. **Colocar o GLB no projeto:** pasta nova dentro de `public/` (ex.: `public/3d-model/`)
4. **Seção por referência:** salvar uma imagem de design de "3D creator tool" e pedir ao agente para criá-la. Depois: screenshot do container grande + prompt *"remova essa seção e substitua pelo meu modelo 3D"* + **caminho do GLB**
5. Resultado: o modelo no centro, com controles interativos de verdade (não é mockup)
6. **Acabamento:** mudar cores/design da seção, **adicionar imagem de fundo**, trocar as imagens dos cards do bento por visuais melhores, **adicionar footer**

### Ciclo de trabalho (o padrão do vídeo)
```
Pinterest/Dribbble → imagem de referência
→ prompt "recrie este design para a minha marca" (+ imagem)
→ screenshot do que ficou ruim → prompt de correção (+ screenshot)
→ próximo componente
```

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **Primeiro e último frame bem definidos** | Duas imagens no mesmo formato, mesma dimensão e estilo, para a IA interpolar |
| **16:9 e mesmas dimensões nas duas** | Evita saltos e cortes na animação |
| **Nomear arquivos de forma clara** | `first-frame` / `last-frame` antes de enviar ao modelo de vídeo |
| **Trocar de modelo se não gostar** | Mesmo prompt, outro modelo de vídeo |
| **Parametrizar o prompt de scroll** | Nº do último frame, padrão do nome e caminho da pasta têm que bater com os arquivos reais |
| **Fundo limpo para a animação** | Remover efeitos e imagens do hero antes de aplicar o scroll |
| **Legibilidade sobre animação** | Título bold + text-shadow; refine com uma segunda IA se precisar |
| **Referência visual + screenshot de correção** | Cada seção nasce de uma imagem de referência e é corrigida por print |
| **Modelo barato para UI, forte onde precisa** | "Flash" para seções, modelo de topo só quando necessário |
| **3D: objeto limpo → multi-views → texture → GLB** | Entrada limpa e várias vistas melhoram o modelo |
| **Logos em P&B sem caixa** | Carrossel mais sóbrio e premium |
| **Carrossel em 2 linhas opostas** | Dá movimento sem exigir interação |

### Quando usar na landing page rebuilder
- O cliente tem **produto/SaaS de IA ou tecnologia** e quer hero com scroll + prova social por logos + bento de recursos + demonstração 3D
- **Tarefa típica da skill:** analisar a LP original, extrair as seções (hero, logos, recursos, produto) e reproduzir cada uma por referência + prompt
- Para HTML puro (sem Next.js), copie a lógica: **frames em canvas com scroll** (3.6), **marquee CSS em 2 direções** (3.7), **bento em CSS grid** e `<model-viewer>`/Three.js para o GLB

---

**Fonte**: *"I Built This Interactive 3D Website With AI (Gemini 3.8 Flash)" — y1pM7bS6IY8 (EN)* — 1 transcrição (auto-gerada), ~9KB. Treinado só pela transcrição (sem frames). Os prompts completos ficam na descrição do vídeo; os blocos acima são reconstruídos. Nomes de ferramentas aparecem distorcidos na legenda e foram identificados pelo contexto.

---

## 3.15 Animação de UI "Smooth" (After Effects): Entrada em Cascata + Camadas Abertas em Z + Câmera Giratória
*Fonte: "Smooth UI Animation | After Effects Tutorial | Motion Graphics" — w80bcb_mtiU (Motion Mirror, EN, legenda automática, 18m05s)*

> Mais um tutorial de **After Effects** (vídeo-asset de UI), não de código web. Como na 3.13, serve de receita para produzir o vídeo de "mockup do produto" que entra na LP e de fonte de princípios que traduzimos para CSS 3D. A tradução para web é nossa. As **expressões** (que controlam a profundidade das camadas, a sombra e a opacidade) ficam no arquivo de projeto do autor e **não aparecem na fala**, então não foram reconstruídas.

### Ponto de partida
- Design da UI feito em **PSD** (um dashboard com seções: dashboard, performance e outras)
- Importar como **Composition – Retain Layer Sizes** + **Editable Layer Styles** → cada elemento da UI vira uma camada separada, que é o que permite animar peça por peça
- Composição principal 16:9 ("main comp") com a UI em escala 25%

### Fase 1: Entrada em cascata dos elementos da UI
1. Dentro de cada seção, aplicar o efeito **Transform** em uma camada: keyframe de **posição + opacidade** em ~1 s; no começo, **deslocar levemente** e opacidade **0**
2. **Easy Ease** + ajustar o gráfico (sai rápido, chega devagar)
3. **Copiar o efeito Transform e colar nas outras camadas**; **deslocar cada camada 2 a 3 frames** para sobrepor. Resultado: cascata suave
4. Repetir em cada seção da UI, e **depois nas camadas restantes** da composição, sempre com a mesma animação e deslocamento leve

### Fase 2: Gráfico circular que se desenha
- Círculo com **preenchimento nenhum** e **contorno ~90–100**, centrado sobre o gráfico (Ctrl+Shift para círculo perfeito)
- Efeito **Trim Paths**: *End* de 0 → 100% em 1 s
- **Rotação** do gráfico de −200° → 0° no mesmo intervalo, com Easy Ease
- **Alpha Matte** usando o gráfico original como máscara (pelo *pick whip*)
- O **ícone** do gráfico escala (scale) com um pequeno atraso em relação ao gráfico

### Fase 3: Camadas "abertas" em profundidade (o efeito principal)
1. Copiar todas as camadas da seção principal para a composição da UI e colorir os rótulos para identificá-las
2. Criar um **null "controller"** com 2 *Slider Controls*: **`length`** e **`range`** (nomes exatos, porque as expressões os leem)
3. Converter **todas as camadas em 3D**
4. **Expressão na posição Z de cada camada:** a profundidade reage à **posição do controller** (um "pulso" que passa por cima das camadas, afastando-as em Z conforme length/range)
5. **Sombra projetada (Drop Shadow):** a *distance* e a *opacity* também ligadas por expressão ao controller. Se a sombra ficar forte, reduzir a distância (~150) na expressão e propagar às demais
6. **Animar o controller:** posição saindo da composição → centro em ~15 frames → fora de novo em ~1 s, **em loop**; Easy Ease e *continuous bezier* nos pontos para suavidade
7. **Deslocar o tempo das camadas** conforme a posição, para o pulso parecer natural

### Fase 4: Câmera giratória
- Na "main comp": UI em **3D com Collapse Transformations ligado**; **null 3D pai** com keyframes de **escala + rotação X + rotação Y** (ex.: início escala 30, X −30°, Y −90° → X −10° e Y 0 em ~25 frames; Easy Ease)
- **Segundo null** (filho) com rotação X/Y mais forte (ex.: −20°, 180°) para **virar a UI** de frente para as costas; **duplicar a UI**, girar 180° em Y e afastar um pouco em Z para a face de trás também aparecer (rotação "sem emenda")
- **Terceiro null** (câmera): keyframes de **posição + orientação** (aproxima, desce, volta com 10° de X) com Easy Ease
- **Fundo:** sólido azul escuro; reduzir o Z no controller se estiver muito forte

### Fase 5: Acabamento
- **Brilho varrendo a UI:** duplicar a composição e aplicar **CC Light Sweep** (largura, intensidade de borda, *light reception = cutout*, intensidade de varredura 0) com keyframes de direção/largura/espessura (0 → 200/8 → 0; direção final −360°) + **4-Color Gradient** + **Deep Glow**. Se rápido demais, desacelerar
- **Motion blur:** camada de ajuste com **CC Force Motion Blur** (samples 10, shutter 90)

### Princípios Extraídos

| Princípio | Aplicação |
|-----------|-----------|
| **UI em camadas separadas** | Cada elemento do design é um layer próprio: dá para animar peça por peça |
| **Mesmo preset em todas as peças, com atraso de 2 a 3 frames** | Cascata uniforme que parece "natural" |
| **Entrada = deslocamento leve + opacidade 0 → 1, com ease** | Padrão universal de reveal de UI |
| **Gráfico que se desenha** | Trim Paths (0 → 100%) + rotação + ícone com atraso |
| **Um controlador único para toda a profundidade** | Um null com 2 sliders dirige o Z, a sombra e a opacidade de todas as camadas |
| **Sombra proporcional à altura** | Quanto mais a camada sobe em Z, maior e mais suave a sombra |
| **Câmera como sequência de nulls pai/filho** | Escala + rotação + posição separadas em níveis |
| **Girar para mostrar o "verso"** | Duplicar a UI a 180° dá rotação sem emenda |
| **Brilho que varre + glow + motion blur** | Os 3 acabamentos que unificam a cena |

### Tradução para a landing page (nossa interpretação)
| Efeito no vídeo | Equivalente web |
|-----------------|-----------------|
| Entrada em cascata dos elementos da UI | `animation-delay: calc(var(--i) * 60–100ms)`, `translateY(12px)` + `opacity` com `cubic-bezier(.16,1,.3,1)` (3.x e seção 1) |
| Camadas "abertas" em profundidade | Container com `perspective: 1200px` + `transform-style: preserve-3d`; cada camada com `translateZ(var(--z))` e sombra maior com o Z |
| Controller que dirige o Z | Uma variável CSS (`--p` 0→1) atualizada pelo scroll/ponteiro; cada camada calcula `--z` e `--shadow` com `calc()` |
| Câmera que gira a UI | `rotateX/rotateY` no container ligados ao scroll (GSAP ScrollTrigger scrub, 3.6/3.10) |
| Brilho que varre | Pseudo-elemento com `linear-gradient` e `mix-blend-mode: screen` animando `transform` |
| Desenho do gráfico | SVG `circle` com `stroke-dasharray`/`stroke-dashoffset` animado |
| Vídeo-asset | MP4/WebM exportado do AE, com poster, `muted loop playsinline` e `prefers-reduced-motion` |

### Quando usar na landing page rebuilder
- Seção de **mockup/dashboard de SaaS ou app** que precisa "ganhar vida" ao entrar na tela
- Preferir a **versão CSS/JS** para o que o usuário controla com scroll; usar **vídeo AE** só quando houver designer de motion e orçamento
- Combinar com a **3.13** (vidro) quando a identidade visual pedir interface translúcida

---

**Fonte**: *"Smooth UI Animation | After Effects Tutorial | Motion Graphics" — w80bcb_mtiU (EN)* — 1 transcrição (auto-gerada), ~9KB. Treinado só pela transcrição (sem frames). Valores numéricos (graus, frames, tamanhos) vêm da fala do autor. As expressões e o PSD estão no arquivo de projeto dele (link na descrição); as expressões foram reconstruídas pela skill na seção 3.15-B (não são as do autor, e não foram testadas no AE). A tabela de tradução para web é interpretação da skill.

### 3.15-B Expressões reconstruídas (para a 3.13 e a 3.15)

> **Não são as expressões do autor.** Ele as mantém no arquivo de projeto (link na descrição) e não as lê em voz alta. Estas foram escritas pela skill para **reproduzir o comportamento descrito**. A matemática foi conferida numa emulação em JavaScript (o pulso passa, a profundidade é máxima sob o controller, a sombra chega a ~150 como o autor recomenda). **Não foram executadas no After Effects**: teste e ajuste os números. Se o projeto original estiver à mão, ele prevalece.

#### A) Camadas abertas em Z reagindo ao controller (3.15)
Pré-requisitos: null chamado **`controller`** com dois *Slider Control* chamados exatamente **`length`** e **`range`**; todas as camadas em **3D**.

**Posição (Alt + clique no cronômetro de *Position* de cada camada):** mantém X/Y e calcula só o Z. Camadas perto do controller sobem em direção à câmera (Z negativo = mais perto).
```javascript
var c   = thisComp.layer("controller");
var len = c.effect("length")("Slider");   // altura máxima do "pulso" (px em Z)
var rng = c.effect("range")("Slider");    // raio de influência (px)

var cx = c.transform.position[0], cy = c.transform.position[1];
var d  = length([value[0], value[1]], [cx, cy]);   // distância XY até o controller
var k  = ease(1 - d / rng, 0, 1, 0, 1);            // 0 longe → 1 sob o controller, suavizado

[value[0], value[1], -len * k];
```
- Suba `length` para um pulso mais alto; suba `range` para um pulso mais largo
- Se as camadas tiverem pai, troque `value[0], value[1]` por `toWorld(anchorPoint)[0]` e `[1]` (e o mesmo no controller com `c.toWorld(c.anchorPoint)`), para comparar no mesmo espaço
- Depois: *Edit → Copy Expression Only* e colar nas demais camadas

**Drop Shadow → Distance:** quanto mais alta a camada, maior a sombra, com teto de ~150 (valor que o autor sugere reduzir).
```javascript
var len = thisComp.layer("controller").effect("length")("Slider");
var h   = Math.abs(transform.position[2]);       // altura atual da camada
linear(h, 0, len, 0, 150);
```

**Drop Shadow → Opacity:** a sombra só aparece quando a camada está elevada.
```javascript
var len = thisComp.layer("controller").effect("length")("Slider");
var h   = Math.abs(transform.position[2]);
linear(h, 0, len, 0, 60);
```
(*Softness* manual, ~mais alto para dar profundidade, como o autor faz.)

#### B) Ponteiro 3D que segue o "Effector" sem ser distorcido (3.13)
O autor usa uma expressão que converte a posição 3D em 2D. O equivalente padrão do AE, em **Position** do vídeo do ponteiro (camada 2D, sem pai):
```javascript
thisComp.layer("Effector").toComp([0, 0, 0]);
```
- `toComp` devolve a posição do null 3D **já projetada na tela pela câmera ativa**, então o ponteiro 2D acompanha o movimento 3D sem sofrer perspectiva
- Se o ponteiro tiver a ponta fora do centro, some o deslocamento: `thisComp.layer("Effector").toComp([0,0,0]) + [dx, dy]`

#### C) "Effector" de proximidade (aproxima, acende e anima o texto) (3.13)
O autor usa um preset pago ("mograph effector") que **não pôde ser reconstruído exatamente**. A ideia por trás dele, com expressões simples, em cada card (todos com o null 3D **`Effector`**):

**Influência (0 a 1) pela distância ao Effector** (use esta linha como base nas três expressões abaixo):
```javascript
var e   = thisComp.layer("Effector");
var raio = 500;                                    // raio de influência (ajuste)
var p   = toWorld(anchorPoint);                    // posição do card no mundo
var d   = length(p, e.toWorld(e.anchorPoint));
var inf = ease(1 - d / raio, 0, 1, 0, 1);          // 0 longe → 1 em cima
```
**Position do card** (puxa em direção à câmera):
```javascript
// [mesma base acima]
value + [0, 0, -120 * inf];
```
**Cor do preenchimento** (azul → branco com a proximidade):
```javascript
// [mesma base acima]
var de = hexToRgb("2F6BFF"), para = [1, 1, 1, 1];   // troque pelo hex da sua paleta
linear(inf, 0, 1, de, para);
```
**Time Remap da composição de texto** (anima a "selection animation" entre 4 s e 6 s conforme a proximidade):
```javascript
// [mesma base acima, com anchorPoint da comp de texto copiado se for precomp]
linear(inf, 0, 1, 4, 6);     // tempo interno: 4 s (apagado) → 6 s (aceso)
```
- Como o autor avisou, se a camada for uma **composição**, o *anchor point* precisa estar certo (no exemplo, `960, 180, 0`); com `toWorld(anchorPoint)` isso já é coberto
- Para um efeito "de ponteiro" suave, anime a **posição do Effector** com Easy Ease, como no vídeo

#### Como usar na skill
- Para **vídeo-asset**: use A) e C) dentro do After Effects
- Para **web**: a mesma lógica vira `distância = hypot(pointer - cardCenter)`, `inf = clamp(1 - d/raio, 0, 1)` → `--glow`, `translateZ` e `color-mix()` (ver as tabelas de tradução das seções 3.13 e 3.15)
