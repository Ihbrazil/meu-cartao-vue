<template>
  <Header />
  <Hero />
  <Sobre />
  <Projetos />
  <Skills />
  <Depoimentos />
  <Pacotes />
  <FaleConosco />
  <Contato />
  <Footer />
</template>

<script>
import Header from "./components/Header.vue"
import Hero from "./components/Hero.vue"
import Sobre from "./components/Sobre.vue"
import Projetos from "./components/Projetos.vue"
import Skills from "./components/Skills.vue"
import Depoimentos from "./components/Depoimentos.vue"
import Pacotes from "./components/Pacotes.vue"
import FaleConosco from "./components/FaleConosco.vue"
import Contato from "./components/Contato.vue"
import Footer from "./components/Footer.vue"

export default {
  components: {
    Header,
    Hero,
    Sobre,
    Projetos,
    Skills,
    Depoimentos,
    Pacotes,
    FaleConosco,
    Contato,
    Footer
  }
}
</script>

<style>

</style>