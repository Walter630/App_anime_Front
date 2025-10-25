<template>
  <v-container fluid style="background-color: #FFEDCD; height: 100vh;">
    <v-card class="pa-10  ma-auto " width="600px" border="1" elevation="4">
      <div class="mb-6">
        <img src="#" alt="AniVerse Logo" style="width: 80px; height: auto;" />
      </div>

      <form style="width: 330px; margin: auto;" @submit.prevent="addUsuario()">
        <v-card-title class="text-h4 mb-3">Cadastro</v-card-title>
        <div class="text-left font-weight-bold mb-1">Nome</div>
        <v-text-field
          label="Digite seu nome"
          v-model="nome"
          prepend-inner-icon="mdi-account"
          variant="outlined"
          class="mb-3"
          placeholder="Nome"
        >
        </v-text-field>
        <div class="text-left font-weight-bold mb-1">Email</div>
        <v-text-field
          label="exemplo@gmail.com"
          v-model="email"
          :rules="emailRules"
          prepend-inner-icon="mdi-account"
          variant="outlined"
          class="mb-4"
          placeholder="hsahd@gmail.com"
        >
        </v-text-field>

        <small
          v-if="mensagem && mensagemTipo === 'error' && !email.includes('@gmail.com')"
          class="text-error"
        >
          {{ mensagem }}
        </small>

        <div class="text-left font-weight-bold mb-1">Senha</div>
        <v-text-field
          label="Digite sua senha"
          v-model="senha"
          :rules="senhaRules"
          type="password"
          prepend-inner-icon="mdi-lock"
          variant="outlined"
          class="mb-4"
        >
        </v-text-field>

        <small
          v-if="mensagem && mensagemTipo === 'error' && senha.length < 8"
          class="text-error"
        >
          {{ mensagem }}
        </small>

        <v-btn color="#E54040" block class="text-white" type="submit" :loading="loading" height="45">
          ENTRAR <v-icon end>mdi-arrow-right</v-icon>
        </v-btn>

        <div class="d-flex mb-4 mt-8 text-caption">
          Ja tem conta?
        </div>

        <v-btn color="black" block class="text-white mb-8" @click="$router.push('/login')" height="45">
          ENTRAR
        </v-btn>

        <div class="text-caption" style="text-align: center; ">
          Termos e condições
          <span style="font-size: 1.5em; vertical-align: middle;">•</span>
          Política de privacidade
        </div>
      </form>

      <v-snackbar v-model="snackbar.visible" :color="snackbar.type" top right>
        {{ snackbar.message }}
        <v-btn color="white" text @click="snackbar.visible = false">Fechar</v-btn>
      </v-snackbar>
    </v-card>

  </v-container>
</template>

<script>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { useTodoStore } from "@/stores/todoStore";

export default {
  name: "UsuarioList",
  setup() {
    const todoStore = useTodoStore();
    const router = useRouter();

    const email = ref("");
    const nome = ref("");
    const senha = ref("");
    const mensagem = ref("");
    const mensagemTipo = ref(""); // success, error, info, warning
    const snackbar = ref({
      visible: false,
      message: "",
      type: "success",
    });

    const emailRules = [
      (v) => !!v || "O e-mail é obrigatório",
      (v) => /.+@gmail\.com$/.test(v) || "O e-mail deve ser do tipo @gmail.com",
    ];

    const senhaRules = [
      (v) => !!v || "A senha é obrigatória",
      (v) => v.length >= 8 || "A senha deve ter no mínimo 8 caracteres",
    ];

    const addUsuario = async () => {
      // Prevenção de email inválido e senha curta
      if (!email.value.includes("@gmail.com")) {
        mensagem.value = "Email inválido: use @gmail.com";
        mensagemTipo.value = "error";
        return;
      }

      if (senha.value.length < 8) {
        mensagem.value = "Senha muito curta (mínimo 8 caracteres)";
        mensagemTipo.value = "error";
        return;
      }

      let isRedirecting = false; // Controla o redirecionamento

      try {
        // Chama a função para adicionar usuário
        await todoStore.addUsuario({
          name: nome.value,
          email: email.value,
          senha: senha.value,
        });

        // Após sucesso no cadastro, faz login automaticamente
        todoStore.setUsuarioLogado({
          name: nome.value,
          email: email.value,
        });

        // Mostra snackbar de sucesso
        snackbar.value = {
          visible: true,
          message: "Usuário cadastrado com sucesso!",
          type: "success",
        };

        // Limpa campos
        nome.value = "";
        email.value = "";
        senha.value = "";

        // Marca redirecionamento como permitido
        isRedirecting = true;

        // Redireciona para a página home após um tempo
        setTimeout(() => {
          if (isRedirecting) {
            router.push("/home");
          }
        }, 1000);
      } catch (error) {
        // Se ocorrer erro de email duplicado
        if (error.response && error.response.status === 409) {
          snackbar.value = {
            visible: true,
            message: "Email já cadastrado!",
            type: "error",
          };
        } else {
          snackbar.value = {
            visible: true,
            message: "Erro ao cadastrar usuário.",
            type: "error",
          };
        }

        // Impede o redirecionamento caso erro
        isRedirecting = false; // Impede navegação

        return; // Não prossegue com o código, cancelando o redirecionamento
      }
    };
    return {
      email,
      nome,
      senha,
      mensagem,
      mensagemTipo,
      snackbar,
      addUsuario,
      emailRules,
      senhaRules,
    };
  },
};
</script>

<style>

</style>
