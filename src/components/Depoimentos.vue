<template>
  <section id="depoimentos" class="section-depoimentos py-5">
    <div class="container">

      <h2 class="depoimentos-titulo text-center mb-4">
        Depoimentos
      </h2>

      <div 
        id="carouselDepoimentos"
        class="carousel slide carousel-fade depoimentos-card"
        data-bs-ride="carousel"
        data-bs-interval="5000"
        data-bs-pause="hover"
      >

        <!-- Slides -->
        <div class="carousel-inner text-center">
          <div
            v-for="(item, index) in depoimentos"
            :key="'slide-' + index"
            :class="['carousel-item', { active: index === 0 }]"
          >
            <p class="depoimento-texto">
              "{{ item.texto }}"
            </p>
            <small class="depoimento-autor">— {{ item.autor }} —</small>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
    import { onMounted } from "vue"

    const depoimentos = [
        {
            texto: "Isaias entregou nosso site antes do prazo e superou expectativas!",
            autor: "Cliente A"
        },
        {
            texto: "Profissional dedicado e criativo, recomendo fortemente.",
            autor: "Cliente B"
        },
        {
            texto: "Nosso sistema ficou incrível e fácil de usar.",
            autor: "Cliente C"
        }
    ]

    onMounted(() => {
        const el = document.getElementById("carouselDepoimentos")
        if (el) {
            new bootstrap.Carousel(el, {
            interval: 5000,
            ride: "carousel",
            pause: "hover",
            wrap: true
            })
        }
    });
</script>

<style scoped>
/* ===== CONTROLES PREMIUM ===== */
.carousel-control-prev:hover .carousel-control-prev-icon,
.carousel-control-next:hover .carousel-control-next-icon {
  transform: scale(1.2);
}

/* ===== CARD PREMIUM ===== */
.depoimentos-card {
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(12px);
  border-radius: 20px;
  padding: 40px 20px;
  position: relative;
  border: 2px solid transparent;
  background-clip: padding-box;
}

/* ===== BORDA GRADIENTE ANIMADA ===== */
.depoimentos-card::before {
    content: "";
    position: absolute;
    inset: 0;
    border-radius: 20px;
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

/* ===== TEXTO ===== */
.depoimento-texto {
  font-size: 1.3rem;
  font-weight: 600;
  line-height: 1.6;
  margin-bottom: 10px;
}

.depoimento-autor {
  font-size: 1rem;
  opacity: 0.7;
}

/* ===== ANIMAÇÃO ===== */
@keyframes borderFlow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
</style>