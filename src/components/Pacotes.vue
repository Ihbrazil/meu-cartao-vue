<template>
  <section id="pacotes" class="container py-5 section">

    <h2 class="text-center mb-4">Pacotes</h2>

    <div class="row text-center mt-5">
      <div 
        class="col-12 col-md-4 mb-4 pacote-premium"
        v-for="pacote in pacotes"
        :key="pacote.titulo"
      >
        <div class="pacote-inner">

          <h3 class="pacote-titulo">{{ pacote.titulo }}</h3>
          <p class="pacote-descricao">{{ pacote.descricao }}</p>
          <p class="pacote-preco">{{ pacote.preco }}</p>

          <a href="#faleconosco" class="btn-pacote">
            Contratar
          </a>

        </div>
      </div>
    </div>

  </section>
</template>

<script setup>
    const pacotes = [
        {
            titulo: "Pacote Básico",
            descricao: "Landing page simples e responsiva.",
            preco: "R$ 999"
        },
        {
            titulo: "Pacote Profissional",
            descricao: "Site completo com integração de banco de dados.",
            preco: "R$ 2.499"
        },
        {
            titulo: "Pacote Premium",
            descricao: "Sistema personalizado com dashboard e API.",
            preco: "R$ 4.999"
        }
    ];
</script>


<style scoped>
/* ===== PACOTES ULTRA PREMIUM ===== */
#pacotes {
    padding-top: 90px;
    padding-bottom: 90px;
    background: linear-gradient(180deg, #ffffff 0%, #f7f9fc 100%);
}

/* ===== TÍTULO ===== */
#pacotes h2 {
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

/* ===== CARD PREMIUM ===== */
.pacote-premium {
    perspective: 1000px;
    animation: staggerFade 0.8s ease forwards;
}

.pacote-premium:nth-child(1) { animation-delay: 0.1s; }
.pacote-premium:nth-child(2) { animation-delay: 0.25s; }
.pacote-premium:nth-child(3) { animation-delay: 0.4s; }

.pacote-inner {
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
.pacote-inner::before {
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
    pointer-events: none;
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
.pacote-inner:hover {
    transform: translateY(-10px) rotateX(6deg);
    box-shadow: 0 18px 40px rgba(0,0,0,0.15);
}

/* ===== TÍTULO ===== */
.pacote-titulo {
    font-size: 1.5rem;
    font-weight: 800;
    color: var(--azul);
    margin-bottom: 12px;
}

/* ===== DESCRIÇÃO ===== */
.pacote-descricao {
    font-size: 1.05rem;
    color: var(--preto);
    opacity: 0.85;
    margin-bottom: 18px;
}

/* ===== PREÇO ===== */
.pacote-preco {
    font-size: 1.4rem;
    font-weight: 900;
    color: var(--verde);
    margin-bottom: 22px;
}

/* ===== BOTÃO ===== */
.btn-pacote {
  display: inline-block;
  padding: 12px 26px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.55); /* mais discreto */
  backdrop-filter: blur(10px);
  border: 2px solid transparent;
  background-clip: padding-box;
  position: relative;
  font-weight: 700;
  color: var(--preto);
  text-decoration: none;
  transition: all 0.3s ease;
}

/* ===== BORDA GRADIENTE ANIMADA ===== */
.btn-pacote::before {
    content: "";
    position: absolute;
    inset: 0;
    border-radius: 14px;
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
    pointer-events: none;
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
.btn-pacote:hover {
  transform: translateY(-4px) scale(1.05);
  color: var(--azul);
  background: rgba(255, 255, 255, 0.75); /* leve aumento de brilho */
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

/* ===== RESPONSIVO ===== */
@media (max-width: 600px) {
    #pacotes h2 {
        font-size: 2.2rem;
    }
}
</style>