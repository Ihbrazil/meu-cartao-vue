<template>
  <header class="topo">
    <nav class="navbar navbar-expand-lg fixed-top" aria-label="Navegação principal">
      <div class="container">

        <!-- LOGO + TÍTULO -->
        <a class="navbar-brand d-flex align-items-center gap-2" :href="header.logoLink">
          <img 
            :src="header.logoSrc" 
            :alt="header.logoAlt" 
            class="logo-header"
          >
          <span>{{ header.titulo }}</span>
        </a>

        <!-- BOTÃO MOBILE -->
        <button 
          class="navbar-toggler custom-toggler" 
          type="button" 
          data-bs-toggle="collapse" 
          data-bs-target="#navbarNav"
        >
          <span class="navbar-toggler-icon"></span>
        </button>

        <!-- MENU DINÂMICO -->
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav ms-auto">
            <li 
              class="nav-item"
              v-for="item in header.menu"
              :key="item.texto"
            >
              <a class="nav-link" :href="item.link">
                {{ item.texto }}
              </a>
            </li>
          </ul>
        </div>

      </div>
    </nav>
  </header>
</template>

<script setup>
  import { onMounted } from "vue";

  onMounted(() => {
    const navLinks = document.querySelectorAll(".nav-link");
    const navbarCollapse = document.getElementById("navbarNav");

    navLinks.forEach(link => {
      link.addEventListener("click", () => {
        const bsCollapse = new bootstrap.Collapse(navbarCollapse, {
          toggle: false
        });
        bsCollapse.hide();
      });
    });
  });

  const header = {
    logoSrc: "/imagens/ihbrazilfullstack-logo.jpg",
    logoAlt: "Logo ihbrazil",
    logoLink: "#hero",
    titulo: "ihbrazil Full Stack",

    menu: [
      { texto: "Sobre", link: "#sobre" },
      { texto: "Projetos", link: "#projetos" },
      { texto: "Skills", link: "#skills" },
      { texto: "Depoimentos", link: "#depoimentos" },
      { texto: "Pacotes", link: "#pacotes" },
      {texto: "Fale Conosco", link: "#faleconosco" },
      { texto: "Contato", link: "#contato" }
    ]
  };
</script>

<style scoped>
  /* ===== HEADER ===== */
  /* ===== Fundo do Header ===== */
  .topo ::v-deep(.navbar){
    background: linear-gradient(90deg, #012169, #003399);
    border-bottom: 2px solid var(--amarelo);
    padding: 0.5rem 0;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 1000;
    box-shadow: 0 4px 10px rgba(0,0,0,0.15);
  }

  /* ===== LOGO + TÍTULO ===== */
  .logo-header {
    width: 32px;
    height: 32px;
    border-radius: 50%;
    object-fit: cover;
    border: 2px solid var(--amarelo);
    transition: transform 0.3s ease;
  }
  .navbar-brand:hover .logo-header {
    transform: scale(1.1);
  }

  /* ===== LINKS DO MENU ===== */
  .navbar-brand {
    font-weight: 700;
    font-size: 1.25rem;
    color: var(--branco);
  }
  .navbar-brand:hover {
    color: var(--amarelo);
  }
  .nav-link {
    color: var(--branco);
    font-weight: 600;
    padding: 0.6rem 1rem;
    transition: all 0.3s ease;
  }
  .nav-link:hover {
    color: var(--amarelo);
    transform: translateY(-2px);
  }

  /* ===== BOTÃO SANDUÍCHE CUSTOMIZADO (VERDE -> AMARELO COM ROTAÇÃO NO HOVER) ===== */
  .navbar-toggler.custom-toggler {
    border: 2px solid var(--verde);
    border-radius: 8px;
    padding: 6px 10px;
    transition: transform 0.3s ease, border-color 0.3s ease, background-color 0.3s ease;
  }
  .navbar-toggler.custom-toggler:hover {
    border-color: var(--amarelo);
    background-color: rgba(255, 204, 41, 0.08);
    transform: rotate(5deg);
  }
  .custom-toggler .navbar-toggler-icon {
    width: 1.6rem;
    height: 1.6rem;
    background-image: url("data:image/svg+xml;charset=utf8,%3Csvg viewBox='0 0 30 30' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath stroke='rgba(0,151,57,1)' stroke-width='2' stroke-linecap='round' stroke-miterlimit='10' d='M4 7h22M4 15h22M4 23h22'/%3E%3C/svg%3E");
    transition: background-image 0.3s ease, transform 0.3s ease;
  }
  .custom-toggler:hover .navbar-toggler-icon {
    background-image: url("data:image/svg+xml;charset=utf8,%3Csvg viewBox='0 0 30 30' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath stroke='rgba(255,204,41,1)' stroke-width='2' stroke-linecap='round' stroke-miterlimit='10' d='M4 7h22M4 15h22M4 23h22'/%3E%3C/svg%3E");
    transform: rotate(90deg);
  }
  
  /* ===== RESPONSIVO ===== */
  @media (max-width: 991px) {
    .nav-link {
      padding: 0.8rem 0;
      text-align: center;
    }
  }
</style>