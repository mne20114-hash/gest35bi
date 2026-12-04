# Skill de Designer de Animações + Web Designer 3D

## 1. Skill de Designer de Animações

### Princípios de animação para LP

- **Purpose over decoration**: cada animação deve guiar o olhar ou recompensar a ação
- **60fps first**: use `transform` e `opacity` — nunca animar `width`, `height`, `top`, `left`
- **Respeite `prefers-reduced-motion`**: envolva animações em media query
- **Easing natural**: `cubic-bezier(0.16, 1, 0.3, 1)` (ease-out spring) para entradas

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

## 2. Treinamento — Vídeos de Referência

### 2.1 Workflow: Sites Animados com Claude AI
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

### 2.2 Integração 3D com Spline + HTML/CSS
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

### 2.3 Site de Produto 3D com Scroll Animation + IA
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
