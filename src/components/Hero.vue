<template>
  <section 
    id="hero" 
    class="vh-100 d-flex flex-column justify-content-center align-items-center text-center section"
  >
    <img 
      :src="hero.imagem"
      :alt="hero.alt"
      class="rounded-circle mb-3"
      :width="hero.imgWidth"
      :height="hero.imgHeight"
    >

    <h1 class="animate__animated animate__fadeInDown">
      {{ hero.titulo }}
    </h1>

    <p class="lead animate__animated animate__fadeInUp">
      {{ hero.subtitulo }}
    </p>

    <div class="d-flex gap-2 mt-3">
        <a :href="hero.cvLink" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
            {{ hero.cvTexto }}
        </a>

      <a :href="hero.projetosLink" target="_blank" rel="noopener noreferrer" class="btn btn-secondary">
        {{ hero.projetosTexto }}
      </a>
    </div>
  </section>
</template>

<script setup>
    const hero = {
        imagem: "/imagens/ihbrazilfullstack-logo.jpg",
        alt: "Foto de Isaias",
        imgWidth: 120,
        imgHeight: 120,

        titulo: "ihbrazil - Desenvolvedor Full Stack",
        subtitulo: "Currículo, projetos e soluções digitais",

        cvLink: "http://lattes.cnpq.br/6924639631412482",
        cvTexto: "Baixar CV",

        projetosLink: "https://github.com/Ihbrazil",
        projetosTexto: "Ver projetos"
    };
</script>

<style scoped>
/* ===== HERO ===== */
#hero {
  min-height: 100vh;
  padding-top: 100px; /* compensar navbar fixa */
  padding-bottom: 40px;
  background-image:
    linear-gradient(rgba(0, 0, 0, 0.75), rgba(0, 0, 0, 0.55)),
    url("/imagens/gif/brasil.gif");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  color: var(--branco);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

/* ===== TÍTULO ===== */
#hero h1 {
  color: var(--amarelo);
  font-size: 2.4rem;
  font-weight: 800;
  letter-spacing: 1px;
  animation: fadeInDown 1.3s ease;
}

/* ===== SUBTÍTULO ===== */
#hero p {
  font-size: 1.2rem;
  max-width: 480px;
  margin: 0 auto;
  animation: fadeInUp 1.6s ease;
}

/* ===== IMAGEM ===== */
#hero img {
  border-radius: 50%;
  border: 4px solid var(--branco);
  width: 150px;
  height: 150px;
  object-fit: cover;
  animation: fadeIn 1.8s ease;
  box-shadow: 0 0 20px rgba(255,255,255,0.25);
}

/* ===== BOTÕES ===== */
.btn-primary,
.btn-secondary {
  padding: 10px 22px;
  font-size: 1.05rem;
  font-weight: 600;
  border-radius: 10px;
  transition: all 0.3s ease;
}

/* Botão CV */
.btn-primary {
  background-color: var(--preto);
  border: 2px solid var(--verde);
  color: var(--verde);
}
.btn-primary:hover {
  background-color: var(--preto);
  border-color: var(--amarelo);
  color: var(--amarelo);
  transform: translateY(-3px);
}

/* Botão Projetos */
.btn-secondary {
  background-color: var(--preto);
  border: 2px solid var(--amarelo);
  color: var(--amarelo);
}
.btn-secondary:hover {
  background-color: var(--preto);
  border-color: var(--verde);
  color: var(--verde);
  transform: translateY(-3px);
}

/* ===== RESPONSIVO ===== */
@media (max-width: 600px) {
  #hero h1 {
    font-size: 1.9rem;
  }
  #hero p {
    font-size: 1rem;
    padding: 0 20px;
  }
  #hero img {
    width: 120px;
    height: 120px;
  }
}
</style>