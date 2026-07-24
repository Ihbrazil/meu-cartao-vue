<template>
  <footer class="footer-brasil text-center py-3">
    <p>{{ footer.textoPrincipal }}</p>

    <p>
      <a 
        :href="footer.programador.link" 
        target="_blank" 
        rel="noopener noreferrer"
        class="footer-link"
      >
        {{ footer.programador.texto }}
      </a>
    </p>
  </footer>
</template>


<script setup>
    const footer = {
        textoPrincipal: "© 2026 ihbrazil Full Stack — Transformando ideias em realidade digital.",

        programador: {
            texto: "Seja um Programador",
            link: "https://www.devmedia.com.br/join/?member=isaias-36&origem=trial"
        }
    };
</script>


<style scoped>
/* Fundo igual ao Header */
.footer-brasil {
  background: linear-gradient(90deg, #012169, #003399);
  border-top: 2px solid var(--amarelo);
  color: var(--branco);
  box-shadow: 0 -4px 10px rgba(0,0,0,0.15);
}

.footer-link {
  color: var(--branco);
  font-weight: 600;
  text-decoration: none;
  transition: all 0.3s ease;
}

.footer-link:hover {
  color: var(--amarelo);
  transform: translateY(-2px);
}
</style>