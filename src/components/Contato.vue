<template>
  <section id="contato" class="container py-5 text-center section">

    <h2 class="mb-4 contato-titulo">{{ contato.titulo }}</h2>

    <p class="mx-auto contato-descricao">
      {{ contato.descricao }}
    </p>

    <div class="contato-botoes">

      <a 
        v-for="item in contato.links"
        :key="item.texto"
        :href="item.url"
        class="btn-contato"
        target="_blank"
        rel="noopener noreferrer"
      >
        <i :class="item.icone"></i> {{ item.texto }}
      </a>

    </div>

  </section>
</template>

<script setup>
const contato = {
  titulo: "Entre em contato",

  descricao:
    "Vamos conversar sobre seu projeto! Respondo rápido e posso sugerir caminhos técnicos e de negócio.",

  links: [
    {
      texto: "WhatsApp",
      url: "https://wa.me/5532935055295",
      icone: "bi bi-whatsapp"
    },
    {
      texto: "E-mail",
      url: "mailto:ihbrazilfullstack@gmail.com",
      icone: "bi bi-envelope-fill"
    },
    {
      texto: "GitHub",
      url: "https://github.com/Ihbrazil",
      icone: "bi bi-github"
    },
    {
      texto: "LinkedIn",
      url: "https://linkedin.com/in/ihbrazil",
      icone: "bi bi-linkedin"
    }
  ]
};
</script>

<style scoped>
/* ===== CONTATO ULTRA PREMIUM ===== */
#contato {
  padding-top: 90px;
  padding-bottom: 90px;
  background: linear-gradient(180deg, #ffffff 0%, #f7f9fc 100%);
}

/* ===== TÍTULO ===== */
.contato-titulo {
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
.contato-descricao {
  max-width: 680px;
  font-size: 1.15rem;
  line-height: 1.7;
  opacity: 0.9;
  margin-bottom: 40px;
}

/* ===== BOTÕES ===== */
.contato-botoes {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  justify-content: center;
  margin-top: 20px;
}

.btn-contato {
  display: inline-block;
  padding: 12px 26px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.6);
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
.btn-contato::before {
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
.btn-contato:hover {
  transform: translateY(-4px) scale(1.05);
  color: var(--azul);
}

/* ===== ÍCONES ===== */
.btn-contato i {
  margin-right: 6px;
  font-size: 1.2rem;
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
  .contato-titulo {
    font-size: 2.2rem;
  }
  .btn-contato {
    width: 100%;
    text-align: center;
  }
}
</style>