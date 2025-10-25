<template>
  <v-container fluid style="background-color: #FFEDCD; height: 100vh;">
  <v-card class="pa-10  ma-auto " width="600px" border="1" elevation="4">
    <div class="mb-6">
      <img src="#" alt="AniVerse Logo" style="width: 80px; height: auto;" />
    </div>

    <form style="width: 348px; margin: auto;" @submit.prevent="login">
      <v-card-title class="text-h6  mb-6 pa-0">
        Bem vindo de volta
      </v-card-title>
      <div class="text-left font-weight-bold mb-1">Email</div>
      <v-text-field
          v-model="email"
          label="Digite seu email"
          variant="outlined"
          hide-details
          class="mb-6"
          density="compact"
      />

      <small v-if="mensagem && mensagemTipo === 'error'" class="text-error d-block mb-3 text-left">
        {{ mensagem }}
      </small>

      <div class="text-left font-weight-bold mb-1">Senha</div>
      <v-text-field
          v-model="senha"
          label="Digite sua senha"
          type="password"
          variant="outlined"
          hide-details
          class="mb-8"
          density="compact"
      />

      <v-btn color="#E54040" block class="text-white" type="submit" :loading="loading" height="45">
        ENTRAR <v-icon end>mdi-arrow-right</v-icon>
      </v-btn>

      <div class="d-flex mb-4 mt-8 text-caption">
        Não tem conta ainda?
      </div>

      <v-btn color="black" block class="text-white mb-8" @click="router.push('/register')" height="45">
        CRIAR UMA NOVA CONTA
      </v-btn>

      <div class="text-caption" style="text-align: center; ">
        Termos e condições
        <span style="font-size: 1.5em; vertical-align: middle;">•</span>
        Política de privacidade
      </div>
    </form>
  </v-card>
  </v-container>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { useTodoStore } from "@/stores/todoStore";

const todoStore = useTodoStore();
const router = useRouter();

const email = ref("");
const senha = ref("");
const mensagem = ref("");
const mensagemTipo = ref("");
const loading = ref(false);

const usuariosFixos = [
  { id: 1, nome: "Usuário Comum", email: "usuario@gmail.com", senha: "123456", role: "user" },
  { id: 2, nome: "Administrador", email: "admin@gmail.com", senha: "admin123", role: "admin" },
];

const login = () => {
  mensagem.value = "";
  loading.value = true;

  setTimeout(() => {
    const usuarioEncontrado = usuariosFixos.find(
        u => u.email === email.value && u.senha === senha.value
    );

    if (usuarioEncontrado) {
      const usuarioLogado = {
        id: usuarioEncontrado.id,
        nome: usuarioEncontrado.nome,
        email: usuarioEncontrado.email,
        role: usuarioEncontrado.role,
        token: "fake-jwt-token-" + Date.now(),
      };

      todoStore.setUsuarioLogado(usuarioLogado);
      localStorage.setItem("usuarioLogado", JSON.stringify(usuarioLogado));

      email.value = "";
      senha.value = "";

      router.push("/home");
    } else {
      mensagem.value = "E-mail ou senha incorretos.";
      mensagemTipo.value = "error";
    }

    loading.value = false;
  }, 800);
};
// Funções não usadas no template foram removidas, como 'esqueceuSenha'
</script>

<style scoped>
.text-white {
  color: white !important;
}

/* Garante que o texto de erro não tenha padding grande, se aplicado por padrão */
.text-error {
  /* Ajuste para que a mensagem de erro não ocupe o espaço de um helper-text normal */
  font-size: 0.75rem;
}
</style>