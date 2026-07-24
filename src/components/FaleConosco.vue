<template>
  <section id="faleconosco" class="section-fale py-5">
    <div class="container">

      <!-- TÍTULO PREMIUM -->
      <h2 class="fale-titulo text-center mb-5">
        Fale Conosco
      </h2>

      <!-- CONTAINER PREMIUM -->
      <div class="fale-card">

        <!-- FORMULÁRIO -->
        <form 
          v-if="!sucesso && !erroGlobal" 
          class="fale-form" 
          @submit.prevent="handleSubmit"
        >

          <!-- NOME -->
          <div class="form-group">
            <label for="nome" class="form-label">Nome completo</label>
            <input 
              type="text"
              id="nome"
              v-model="form.nome"
              class="form-input"
              placeholder="Digite seu nome completo"
              @blur="validateField('nome')"
              required
            >
            <div class="error-message" v-if="errors.nome">{{ errors.nome }}</div>
          </div>

          <!-- EMAIL -->
          <div class="form-group">
            <label for="email" class="form-label">E-mail</label>
            <input 
              type="email"
              id="email"
              v-model="form.email"
              class="form-input"
              placeholder="seu@email.com"
              @blur="validateField('email')"
              required
            >
            <div class="error-message" v-if="errors.email">{{ errors.email }}</div>
          </div>

          <!-- TIPO DE PROJETO -->
          <div class="form-group">
            <label for="tipo_de_projeto" class="form-label">Tipo de projeto</label>
            <select 
              id="tipo_de_projeto"
              v-model="form.tipo_de_projeto"
              class="form-select"
              @blur="validateField('tipo_de_projeto')"
              required
            >
              <option value="">Selecione o tipo de projeto</option>
              <option value="Site Institucional">Site Institucional</option>
              <option value="E-commerce">E-commerce</option>
              <option value="Aplicação Web">Aplicação Web</option>
            </select>
            <div class="error-message" v-if="errors.tipo_de_projeto">{{ errors.tipo_de_projeto }}</div>
          </div>

          <!-- DETALHES -->
          <div class="form-group">
            <label for="detalhes_adicionais" class="form-label">Detalhes adicionais</label>
            <textarea 
              id="detalhes_adicionais"
              v-model="form.detalhes_adicionais"
              class="form-textarea"
              placeholder="Descreva seu projeto..."
              rows="5"
              @blur="validateField('detalhes_adicionais')"
              required
            ></textarea>
            <div class="error-message" v-if="errors.detalhes_adicionais">{{ errors.detalhes_adicionais }}</div>
          </div>

          <!-- BOTÃO PREMIUM -->
          <button type="submit" class="submit-btn" :disabled="loading">
            <span class="btn-text">
              {{ loading ? "Enviando..." : "Enviar Projeto" }}
            </span>
            <div class="loading-spinner" v-if="loading"></div>
          </button>

        </form>

        <!-- SUCESSO -->
        <div class="success-message" v-else-if="sucesso">
          <div class="success-icon">✓</div>
          <h3>Projeto enviado com sucesso!</h3>
          <p>Recebemos suas informações e entraremos em contato em breve.</p>
        </div>

        <!-- ERRO -->
        <div class="error-alert" v-else-if="erroGlobal">
          <div class="error-icon">!</div>
          <h3>Erro ao enviar projeto</h3>
          <p>{{ erroGlobal }}</p>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive, ref, onMounted } from "vue"

// === CONFIG SUPABASE ===
const endpoint = "https://nqitpxpjtxmbzfcaqlfu.supabase.co/rest/v1/ihb_fs_captura_leads"
const apiKey =
  "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im5xaXRweHBqdHhtYnpmY2FxbGZ1Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzgwMjYxMjcsImV4cCI6MjA5MzYwMjEyN30.BR2g_J_j7520aHMCTdkh69CBrmZOd-fdo2tAUmnMw-E"

// === FORM DATA ===
const form = reactive({
  nome: "",
  email: "",
  tipo_de_projeto: "",
  detalhes_adicionais: ""
})

// === ERROS ===
const errors = reactive({
  nome: "",
  email: "",
  tipo_de_projeto: "",
  detalhes_adicionais: ""
})

// === ESTADOS ===
const loading = ref(false)
const sucesso = ref(false)
const erroGlobal = ref("")

// === TABELA / LISTAGEM DE LEADS ===
const leads = ref([])

// === FORMATAR DATA ===
function formatDate(date) {
  return new Date(date).toLocaleString("pt-BR")
}

// === BUSCAR LEADS ===
async function loadLeads() {
  try {
    const response = await fetch(`${endpoint}?select=*`, {
      headers: {
        apikey: apiKey,
        Authorization: `Bearer ${apiKey}`
      }
    })
    if (response.ok) {
      leads.value = await response.json()
    }
  } catch (error) {
    console.error("Erro ao carregar lista de leads:", error)
  }
}

// === VALIDAÇÃO ===
function validateField(field) {
  const value = form[field] ? form[field].trim() : ""

  switch (field) {
    case "nome":
      errors.nome =
        value.length < 2
          ? "Nome deve ter pelo menos 2 caracteres."
          : !/^[a-zA-ZÀ-ÿ\s]+$/.test(value)
          ? "Nome deve conter apenas letras e espaços."
          : ""
      break

    case "email":
      errors.email =
        /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)
          ? ""
          : "Digite um e-mail válido."
      break

    case "tipo_de_projeto":
      errors.tipo_de_projeto =
        value ? "" : "Selecione um tipo de projeto válido."
      break

    case "detalhes_adicionais":
      errors.detalhes_adicionais =
        value.length < 10
          ? "Forneça mais detalhes (mínimo 10 caracteres)."
          : ""
      break
  }
}

function validateForm() {
  Object.keys(form).forEach(validateField)
  return Object.values(errors).every((e) => e === "")
}

// === ENVIO AO SUPABASE ===
async function handleSubmit() {
  if (!validateForm()) {
    erroGlobal.value = "Corrija os erros antes de enviar."
    setTimeout(() => { erroGlobal.value = "" }, 5000)
    return
  }

  loading.value = true
  erroGlobal.value = ""

  try {
    const response = await fetch(endpoint, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        apikey: apiKey,
        Authorization: `Bearer ${apiKey}`,
        Prefer: "return=minimal"
      },
      body: JSON.stringify(form)
    })

    if (!response.ok) throw new Error("Erro ao salvar os dados no servidor.")

    // Ativa exibição da mensagem de sucesso (escondendo o formulário)
    sucesso.value = true

    // Limpa os campos do formulário
    Object.keys(form).forEach((key) => (form[key] = ""))

    // Atualiza a tabela local de registros
    await loadLeads()

    // Aguarda 5 segundos, esconde o sucesso e faz o formulário reaparecer
    setTimeout(() => {
      sucesso.value = false
    }, 5000)

  } catch (err) {
    // Ativa exibição do alerta de erro (escondendo o formulário)
    erroGlobal.value = err.message || "Erro inesperado. Tente novamente."
    
    // Aguarda 5 segundos, esconde o erro e permite tentar de novo
    setTimeout(() => {
      erroGlobal.value = ""
    }, 5000)
    
  } finally {
    loading.value = false
  }
}

// === CARREGAR TABELA AO MONTAR ===
onMounted(() => {
  loadLeads()
});
</script>

<style scoped>
/* ===== SEÇÃO ===== */
.section-fale {
  background: linear-gradient(180deg, #ffffff 0%, #f7f9fc 100%);
  padding-top: 90px;
  padding-bottom: 90px;
}

/* ===== TÍTULO ===== */
.fale-titulo {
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
.fale-card {
  max-width: 650px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(12px);
  border-radius: 20px;
  padding: 40px 30px;
  position: relative;
  border: 2px solid transparent;
  background-clip: padding-box;
  animation: fadeIn 0.6s ease;
}

/* ===== BORDA GRADIENTE ANIMADA ===== */
.fale-card::before {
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

/* ===== GRUPOS ===== */
.form-group {
  margin-bottom: 22px;
}

.form-label {
  font-weight: 700;
  color: var(--preto);
  margin-bottom: 6px;
  display: block;
}

/* ===== INPUTS / SELECT / TEXTAREA ===== */
.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 14px 16px;
  border: 2px solid #e5e7eb;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.55);
  backdrop-filter: blur(6px);
  font-size: 1rem;
  transition: all 0.25s ease;
  font-family: inherit;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  border-color: var(--azul);
  background: rgba(255, 255, 255, 0.75);
  box-shadow: 0 0 0 4px rgba(0, 51, 153, 0.15);
  outline: none;
}

/* ===== ERROS ===== */
.error-message {
  margin-top: 6px;
  font-size: 0.9rem;
  color: #dc2626;
  font-weight: 600;
  animation: fadeIn 0.3s ease;
}

.form-input.error,
.form-select.error,
.form-textarea.error {
  border-color: #dc2626;
  background: #fff5f5;
}

/* ===== BOTÃO PREMIUM ===== */
.submit-btn {
  width: 100%;
  padding: 14px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.55);
  backdrop-filter: blur(10px);
  border: 2px solid transparent;
  background-clip: padding-box;
  position: relative;
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--preto);
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* ===== BORDA GRADIENTE ANIMADA DO BOTÃO ===== */
.submit-btn::before {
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
.submit-btn:hover:not(:disabled) {
  transform: translateY(-4px) scale(1.05);
  background: rgba(255, 255, 255, 0.75);
  color: var(--azul);
}

/* ===== DESABILITADO ===== */
.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* ===== LOADING SPINNER ===== */
.loading-spinner {
  width: 18px;
  height: 18px;
  border: 3px solid var(--azul);
  border-top-color: transparent;
  border-radius: 50%;
  margin-left: 10px;
  animation: spin 0.8s linear infinite;
}

/* ===== SUCESSO ===== */
.success-message {
  background: rgba(16, 185, 129, 0.15);
  border: 2px solid #10b981;
  padding: 24px;
  border-radius: 16px;
  text-align: center;
  animation: fadeIn 0.4s ease;
}

.success-icon {
  font-size: 2.5rem;
  color: #10b981;
  margin-bottom: 10px;
}

/* ===== ERRO GLOBAL ===== */
.error-alert {
  background: rgba(220, 38, 38, 0.15);
  border: 2px solid #dc2626;
  padding: 24px;
  border-radius: 16px;
  text-align: center;
  animation: fadeIn 0.4s ease;
}

.error-icon {
  font-size: 2.5rem;
  color: #dc2626;
  margin-bottom: 10px;
}

/* ===== ANIMAÇÕES ===== */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(6px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

@keyframes borderFlow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* ===== RESPONSIVO ===== */
@media (max-width: 600px) {
  .fale-card {
    padding: 26px;
  }

  .fale-titulo {
    font-size: 2rem;
  }
}
</style>