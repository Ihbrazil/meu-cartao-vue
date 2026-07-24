<template>
  <section id="sobre" class="container py-5 section">

    <h2 class="text-center mb-4">Sobre mim</h2>

    <p class="text-center mx-auto descricao-premium">
      {{ descricao }}
    </p>

    <div class="row text-center mt-5">
      <div 
        class="col-12 col-md-4 mb-4 card-premium"
        v-for="item in habilidades"
        :key="item.titulo"
      >
        <div class="card-inner">
          <i :class="item.icone"></i>
          <p>{{ item.titulo }}</p>
        </div>
      </div>
    </div>

  </section>
</template>

<script setup>
  const descricao = 
    "Sou desenvolvedor Full Stack com experiência em HTML, CSS, JavaScript, Node.js e bancos de dados. " +
    "Apaixonado por criar soluções digitais completas, performáticas e responsivas, focadas em impacto real.";

  const habilidades = [
    { icone: "bi bi-code-slash", titulo: "Front-end moderno" },
    { icone: "bi bi-server", titulo: "Back-end robusto" },
    { icone: "bi bi-phone", titulo: "Responsivo" }
  ];
</script>


<style scoped>
/* ===== SOBRE ULTRA PREMIUM ===== */
#sobre {
  padding-top: 90px;
  padding-bottom: 90px;
  background: linear-gradient(180deg, #ffffff 0%, #f7f9fc 100%);
}

/* ===== TÍTULO ===== */
#sobre h2 {
  color: var(--azul);
  font-weight: 900;
  font-size: 2.6rem;
  letter-spacing: 1px;
  text-transform: uppercase;
  margin-bottom: 40px;
  background: linear-gradient(90deg, var(--azul), var(--verde));
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* ===== DESCRIÇÃO ===== */
.descricao-premium {
  max-width: 780px;
  margin: 0 auto;
  font-size: 1.2rem;
  line-height: 1.75;
  color: var(--preto);
  opacity: 0.9;
  animation: fadeIn 1.2s ease;
}

/* ===== CARD PREMIUM ===== */
.card-premium {
  perspective: 1000px;
  animation: staggerFade 0.8s ease forwards;
}

.card-premium:nth-child(1) { animation-delay: 0.1s; }
.card-premium:nth-child(2) { animation-delay: 0.25s; }
.card-premium:nth-child(3) { animation-delay: 0.4s; }

.card-inner {
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(12px);
  border-radius: 18px;
  padding: 40px 20px;
  border: 2px solid transparent;
  background-clip: padding-box;
  position: relative;
  transition: all 0.4s ease;
  box-shadow: 0 12px 32px rgba(0,0,0,0.08);
}

/* ===== BORDA GRADIENTE ANIMADA ===== */
.card-inner::before {
    content: "";
    position: absolute;
    inset: 0;
    border-radius: 18px;
    padding: 2px;
    background: linear-gradient(
      120deg,
      var(--verde),
      var(--amarelo),
      var(--azul),
      var(--verde)
    );
    background-size: 300% 300%;
    animation: borderFlow 4s linear infinite;
    mask:
      linear-gradient(#fff 0 0) content-box,
      linear-gradient(#fff 0 0);
    -webkit-mask:
        linear-gradient(#fff 0 0) content-box,
        linear-gradient(#fff 0 0);
    -webkit-mask-composite: xor;
    mask-composite: exclude;
}

/* ===== HOVER ===== */
.card-inner:hover {
  transform: translateY(-10px) rotateX(6deg);
  box-shadow: 0 18px 40px rgba(0,0,0,0.15);
}

/* ===== ÍCONES ===== */
.card-inner i {
  font-size: 3.4rem;
  color: var(--verde);
  transition: all 0.4s ease;
  filter: drop-shadow(0 0 8px rgba(0,255,100,0.4));
}

.card-inner:hover i {
  color: var(--amarelo);
  transform: scale(1.15);
  filter: drop-shadow(0 0 12px rgba(255,204,41,0.6));
}

/* ===== TÍTULO DO CARD ===== */
.card-inner p {
  margin-top: 18px;
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--azul);
}

/* ===== ANIMAÇÕES ===== */
@keyframes borderFlow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

@keyframes staggerFade {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* ===== RESPONSIVO ===== */
@media (max-width: 600px) {
  #sobre h2 {
    font-size: 2.2rem;
  }
  .descricao-premium {
    font-size: 1.05rem;
    padding: 0 20px;
  }
  .card-inner {
    padding: 30px 16px;
  }
}
</style>
