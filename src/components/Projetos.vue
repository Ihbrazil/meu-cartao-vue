<template>
  <section id="projetos" class="container py-5 section">

    <h2 class="text-center mb-4">Projetos</h2>

    <div class="row mt-5">
      <div 
        class="col-12 col-md-4 mb-4 projeto-premium"
        v-for="projeto in projetos"
        :key="projeto.titulo"
      >
        <div class="projeto-inner">

            <img 
                :src="projeto.imagem"
                :alt="projeto.titulo"
                class="projeto-img"
            >

            <h3 class="projeto-titulo">{{ projeto.titulo }}</h3>
            <p class="projeto-descricao">{{ projeto.descricao }}</p>

            <div class="projeto-botoes">
                <a :href="projeto.link" target="_blank" class="btn-projeto">
                    Ver projeto
                </a>
                
                <a :href="projeto.repo" target="_blank" class="btn-repositorio">
                    Ver repositório
                </a>
            </div>
        </div>
      </div>
    </div>

  </section>
</template>

<script setup>
    const projetos = [
        {
            imagem: "/imagens/prevenus.png",
            titulo: "Prevenus - Prevenção de Doenças Ocupacionais",
            descricao: "Prevenção de doenças ocupacionais em informática para profissionais que tem como ferramenta de trabalho o computador.",
            link: "https://prevenus.com.br",
            repo: "https://github.com/Ihbrazil/prevenus"
        },
        {
            imagem: "/imagens/ro-turismo-e-eventos.png",
            titulo: "RO Turismo e Eventos",
            descricao: "Landing page de turismo responsivo para agência de viagens com foco em conversão e SEO.",
            link: "https://roturismoeeventos.com.br",
            repo: "https://ro-turismo-e-eventos.vercel.app/"
        },
        {
            imagem: "/imagens/palpiteiro.png",
            titulo: "Palpiteiro Flex",
            descricao: "Projeto em HTML, CSS FlexBox e JavaScript para um palpiteiro para a MegaSena, Loto Fácil e Quina da Loteria Federal Brasil.",
            link: "https://palpiteiro-flex-puce.vercel.app/",
            repo: "https://github.com/Ihbrazil/palpiteiro-flex"
        }
    ];
</script>

<style scoped>
/* ===== PROJETOS ===== */
#projetos {
    padding-top: 90px;
    padding-bottom: 90px;
    background: linear-gradient(180deg, #ffffff 0%, #f7f9fc 100%);
}

/* ===== TÍTULO ===== */
#projetos h2 {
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
.projeto-premium {
    perspective: 1000px;
    animation: staggerFade 0.8s ease forwards;
}

.projeto-premium:nth-child(1) { animation-delay: 0.1s; }
.projeto-premium:nth-child(2) { animation-delay: 0.25s; }
.projeto-premium:nth-child(3) { animation-delay: 0.4s; }

.projeto-inner {
    background: rgba(255, 255, 255, 0.6);
    backdrop-filter: blur(12px);
    border-radius: 18px;
    padding: 30px 20px;
    border: 2px solid transparent;
    background-clip: padding-box;
    position: relative;
    transition: all 0.4s ease;
    box-shadow: 0 12px 32px rgba(0,0,0,0.08);
}

/* ===== BORDA GRADIENTE ANIMADA ===== */
.projeto-inner::before {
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
    pointer-events: none; /* Permite que o hover funcione mesmo com a borda animada */
}

/* ===== HOVER ===== */
.projeto-inner:hover {
    transform: translateY(-10px) rotateX(6deg);
    box-shadow: 0 18px 40px rgba(0,0,0,0.15);
}

/* ===== IMAGEM ===== */
.projeto-img {
    width: 100%;
    aspect-ratio: 16 / 9; /* mantém proporção perfeita */
    object-fit: contain; /* não corta a imagem */
    background-color: #fff; /* evita fundo transparente feio */
    border-radius: 12px;
    margin-bottom: 18px;
    box-shadow: 0 6px 20px rgba(0,0,0,0.15);
    transition: transform 0.3s ease;
}

.projeto-inner:hover .projeto-img {
    transform: scale(1.03);
}

/* ===== TÍTULO ===== */
.projeto-titulo {
    font-size: 1.4rem;
    font-weight: 700;
    color: var(--azul);
    margin-bottom: 10px;
}

/* ===== DESCRIÇÃO ===== */
.projeto-descricao {
    font-size: 1.05rem;
    color: var(--preto);
    opacity: 0.85;
    margin-bottom: 20px;
}

/* ===== BOTÕES DE PROJETOS (DISCRETOS PREMIUM) ===== */
.btn-projeto,
.btn-repositorio {
  display: inline-block;
  padding: 12px 26px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.55); /* discreto */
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
.btn-projeto::before,
.btn-repositorio::before {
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
.btn-projeto:hover,
.btn-repositorio:hover {
  transform: translateY(-4px) scale(1.05);
  background: rgba(255, 255, 255, 0.75);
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

/* ===== RESPONSIVO ===== */
@media (max-width: 600px) {
    #projetos h2 {
        font-size: 2.2rem;
    }
    .projeto-img {
    aspect-ratio: 4 / 3; /* mais alto no celular */
    }
    .projeto-botoes a {
        width: 100%;
        text-align: center;
    }
}
</style>