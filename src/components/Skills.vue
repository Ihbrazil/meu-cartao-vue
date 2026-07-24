<template>
  <section id="skills" class="section-skills py-5">
    <div class="container">

      <h2 class="skills-titulo text-center mb-5">
        Skills
      </h2>

      <div class="row justify-content-center">
        <div 
          class="col-md-3 mb-4"
          v-for="skill in skills"
          :key="skill.titulo"
        >
          <div class="skill-card">
            <i :class="skill.icone + ' fs-1 skill-icone'"></i>
            <h5 class="skill-titulo">{{ skill.titulo }}</h5>
            <p class="skill-descricao">{{ skill.descricao }}</p>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
    const skills = [
        {
            icone: "bi bi-code-slash",
            titulo: "Front-end",
            descricao: "HTML, CSS, JavaScript, React"
        },
        {
            icone: "bi bi-server",
            titulo: "Back-end",
            descricao: "Node.js, Express, Python"
        },
        {
            icone: "bi bi-database",
            titulo: "Banco de Dados",
            descricao: "MySQL, MongoDB"
        },
        {
            icone: "bi bi-git",
            titulo: "Versionamento",
            descricao: "Git & GitHub"
        }
    ];
</script>

<style scoped>
/* ===== SEÇÃO ===== */
.section-skills {
  background: linear-gradient(180deg, #ffffff 0%, #f7f9fc 100%);
  padding-top: 90px;
  padding-bottom: 90px;
}

/* ===== TÍTULO ===== */
.skills-titulo {
  font-weight: 900;
  font-size: 2.6rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  background: linear-gradient(90deg, var(--azul), var(--verde));
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* ===== CARD PREMIUM ===== */
.skill-card {
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(12px);
  border-radius: 20px;
  padding: 30px 20px;
  text-align: center;
  border: 2px solid transparent;
  background-clip: padding-box;
  position: relative;
  transition: all 0.3s ease;
}

/* ===== BORDA GRADIENTE ANIMADA ===== */
.skill-card::before {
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

/* ===== ÍCONE ===== */
.skill-icone {
  color: var(--azul);
  margin-bottom: 12px;
  transition: transform 0.3s ease, color 0.3s ease;
}

/* ===== TEXTO ===== */
.skill-titulo {
  font-weight: 700;
  font-size: 1.3rem;
}

.skill-descricao {
  opacity: 0.8;
  font-size: 1rem;
}

/* ===== HOVER ===== */
.skill-card:hover {
  transform: translateY(-6px) scale(1.03);
  background: rgba(255, 255, 255, 0.75);
}

.skill-card:hover .skill-icone {
  transform: scale(1.2);
  color: var(--amarelo);
}

/* ===== ANIMAÇÃO ===== */
@keyframes borderFlow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* ===== RESPONSIVO ===== */
@media (max-width: 600px) {
  .skills-titulo {
    font-size: 2.2rem;
  }
}
</style>