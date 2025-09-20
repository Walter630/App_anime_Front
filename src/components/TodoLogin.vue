<template>
  <v-container
    class="pa-0 d-flex align-center justify-center fill-height"
    fluid
    style="
      background: url('/imgs/Atras.jpg') no-repeat center center / cover;
      min-height: 100vh;
    "
  >
    <v-card class="login pa-6 rounded-xl ma-5" width="400" elevation="4">
      <v-card-title class="text-h4 text-center mb-4"
        ><img src="/LogoYokuso.png" alt="Logo"
      /></v-card-title>

      <form @submit.prevent="login">
        <v-text-field
          label="Usuário"
          v-model="email"
          prepend-inner-icon="mdi-account"
          variant="outlined"
          class="mb-2"
          placeholder="ex: usuario@gmail.com ou admin@gmail.com"
        >
        </v-text-field>

        <small
          v-if="mensagem && mensagemTipo === 'error'"
          class="text-error d-block mb-2"
        >
          {{ mensagem }}
        </small>

        <v-text-field
          label="Senha"
          v-model="senha"
          type="password"
          prepend-inner-icon="mdi-lock"
          variant="outlined"
          class="mb-2"
          placeholder="ex: 123456 ou admin123"
        >
        </v-text-field>

        <div class="d-flex justify-end mb-4">
          <a href="#" @click.prevent="esqueceuSenha" class="text-caption"
            >Esqueceu senha?</a
          >
        </div>

        <v-btn color="#6c63ff" block class="text-white" type="submit" :loading="loading">
          Acessar
        </v-btn>

        <p class="mt-2 text-center text-caption">
          Não tem conta? <router-link to="/cadastro">Cadastre-se</router-link>
        </p>
      </form>
    </v-card>
  </v-container>

  <router-view />
</template>

<script>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { useTodoStore } from "@/stores/todoStore";

export default {
  name: "Login",
  setup() {
    const todoStore = useTodoStore();
    const router = useRouter();

    const email = ref("");
    const senha = ref("");
    const mensagem = ref("");
    const mensagemTipo = ref("");
    const loading = ref(false);

    // 👇 USUÁRIOS FIXOS (SIMULANDO BACKEND)
    const usuariosFixos = [
      {
        id: 1,
        nome: "Usuário Comum",
        email: "usuario@gmail.com",
        senha: "123456",
        role: "user",
      },
      {
        id: 2,
        nome: "Administrador",
        email: "admin@gmail.com",
        senha: "admin123",
        role: "admin",
      },
    ];

    const login = () => {
      mensagem.value = "";
      loading.value = true;

      // Simula delay de rede (opcional, só para UX)
      setTimeout(() => {
        const usuarioEncontrado = usuariosFixos.find(
          (u) => u.email === email.value && u.senha === senha.value
        );

        if (usuarioEncontrado) {
          // ✅ Login bem-sucedido
          const usuarioLogado = {
            id: usuarioEncontrado.id,
            nome: usuarioEncontrado.nome,
            email: usuarioEncontrado.email,
            role: usuarioEncontrado.role,
            token: "fake-jwt-token-" + Date.now(), // Simula token
          };

          // Salva no store
          todoStore.setUsuarioLogado(usuarioLogado);

          // Salva no localStorage (para persistir entre recarregamentos)
          localStorage.setItem("usuarioLogado", JSON.stringify(usuarioLogado));

          // Limpa campos
          email.value = "";
          senha.value = "";

          // Redireciona
          router.push("/home");
        } else {
          // ❌ Credenciais inválidas
          mensagem.value = "E-mail ou senha incorretos.";
          mensagemTipo.value = "error";
        }

        loading.value = false;
      }, 800); // Simula carregamento (opcional)
    };

    const esqueceuSenha = () => {
      alert("Função de recuperação de senha ainda não implementada.");
    };

    return {
      email,
      senha,
      mensagem,
      mensagemTipo,
      loading,
      login,
      esqueceuSenha,
    };
  },
};
</script>

<style scoped>
img {
  height: 100px;
}

.login {
  position: relative;
  height: 75vh;
  display: grid;
  align-items: center;
  background-color: rgba(0, 0, 0, 0.4); /* fundo preto com 40% de opacidade */
  backdrop-filter: blur(4px); /* efeito de desfoque no fundo */
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.v-container {
  padding: 0;
}

.text-white {
  color: white !important;
}
</style>
