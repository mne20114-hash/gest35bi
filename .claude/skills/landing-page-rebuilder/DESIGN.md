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
