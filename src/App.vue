<template>
  <v-app>
      <v-main>
        <!-- Aqui vai o conteúdo das rotas -->
        <router-view />
      </v-main>
  </v-app>
</template>

<script>
import { onMounted, ref } from "vue";
import { useTodoStore } from "@/stores/TodoStore";

export default {
  name: "App",

  setup() {
    const loading = ref(false);
    const todoStore = useTodoStore();

    todoStore.setUsuarioLogado();

    onMounted(async () => {
      loading.value = true;
      // Esperar as ações de pegar os todos e usuários

      loading.value = false;
    });
    // 🔥 carrega se tiver alguém logado

    return {
      loading,
    };
  },
};
</script>

<style>
body {
  margin: 0;
  font-family: 'Roboto', sans-serif;
  background-color: #0f0f0f;
  color: white;
}

</style>
