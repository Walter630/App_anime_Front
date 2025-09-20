<template>
  <v-navigation-drawer v-model="isDrawOpen" color="black" dark>
    <v-list>
      <v-list-subheader class="text-white">Menu</v-list-subheader>
      <v-list-item prepend-icon="mdi-home" @click="router.push('/home')">
        <v-list-item-title>Home</v-list-item-title>
      </v-list-item>

      <v-list-group value="Users">
        <template #activator="{ props }">
          <v-list-item
            v-bind="props"
            prepend-icon="mdi-account-circle"
            title="Usuários"
          ></v-list-item>
        </template>
        <v-list-item prepend-icon="mdi-wizard-hat" @click="router.push('/animes')">
          <v-list-item-title>Animes</v-list-item-title>
        </v-list-item>
        <v-list-item prepend-icon="mdi-information" @click="router.push('/sobre')">
          <v-list-item-title>Sobre</v-list-item-title>
        </v-list-item>
      </v-list-group>
    </v-list>
  </v-navigation-drawer>

  <v-app-bar
    :elevation="scrolling ? 0 : 2"
    color="black"
    dark
    :style="{ backgroundColor: scrolling ? 'transparent' : 'black' }"
  >
    <v-row class="d-flex align-center w-100" no-gutters>
      <v-col cols="auto" class="d-flex align-center">
        <v-app-bar-nav-icon @click="isDrawOpen = !isDrawOpen"></v-app-bar-nav-icon>
        <v-card-title class="pa-0">
          <img src="/LogoYokuso.png" alt="Logo" height="50" style="margin-top: 5px" />
        </v-card-title>
      </v-col>
      <v-col cols="auto" class="d-flex justify-end">
        <v-app-bar-title class="d-none d-md-flex">Yokosu</v-app-bar-title>
      </v-col>
    </v-row>

    <!-- Botão Admin (só aparece se for admin) -->
    <v-btn
      v-if="todoStore.userLogado?.role === 'admin'"
      @click="irPara('admin')"
      color="red"
      class="ml-4"
      variant="tonal"
    >
      <v-icon start>mdi-shield-star</v-icon>
      Admin
    </v-btn>

    <!-- Menu de Perfil do Usuário -->
    <v-menu
      v-if="todoStore.userLogado"
      max-width="250px"
      :close-on-content-click="false"
      location="bottom end"
    >
      <template v-slot:activator="{ props }">
        <v-btn color="primary" v-bind="props" class="ml-2">
          <v-avatar
            size="32"
            :image="todoStore.userLogado.avatar || '/imgs/default-avatar.jpg'"
          ></v-avatar>
        </v-btn>
      </template>

      <v-card class="pa-4">
        <div class="text-center">
          <v-avatar
            size="64"
            :image="todoStore.userLogado.avatar || '/imgs/default-avatar.jpg'"
            class="mb-3"
          ></v-avatar>
          <h3 class="text-h6 font-weight-bold">
            {{ todoStore.userLogado.nome || "Usuário" }}
          </h3>
          <p class="text-caption text-grey">
            {{ todoStore.userLogado.email || "Sem e-mail" }}
          </p>
          <v-divider class="my-3"></v-divider>
          <v-btn
            prepend-icon="mdi-account-edit"
            variant="text"
            rounded
            block
            @click="editarConta"
            class="mb-2"
          >
            Editar conta
          </v-btn>
          <v-divider class="my-3"></v-divider>
          <v-btn
            prepend-icon="mdi-logout"
            variant="text"
            color="red"
            rounded
            block
            @click="logout"
          >
            Sair
          </v-btn>
        </div>
      </v-card>
    </v-menu>

    <!-- Ícones de ação -->
    <v-spacer></v-spacer>
    <v-btn icon @click="router.push('/search')">
      <v-icon>mdi-magnify</v-icon>
    </v-btn>
    <v-btn icon>
      <v-icon>mdi-dots-vertical</v-icon>
    </v-btn>
  </v-app-bar>

  <v-main class="pa-1 fundo-personalizado">
    <PesquisarAnimes />
    <ListaAnimeItens />
  </v-main>

  <v-footer
    class="d-flex align-center justify-center ga-4 flex-wrap py-3"
    color="black"
    dark
  >
    <span>© 2025 Yokosu - Todos os direitos reservados</span>
  </v-footer>
</template>

<script>
import { onMounted, onBeforeUnmount, reactive, ref } from "vue";
import { useRouter } from "vue-router";
import { useTodoStore } from "../stores/todoStore";
import ListaAnimeItens from "./ListaAnimeItens.vue";
import PesquisarAnimes from "./PesquisarAnimes.vue";

export default {
  components: {
    ListaAnimeItens,
    PesquisarAnimes,
  },
  setup() {
    const todoStore = useTodoStore();
    const router = useRouter();
    const isDrawOpen = ref(false);

    const state = reactive({
      scrolling: false,
    });

    const irPara = (pagina) => {
      if (pagina === "admin") {
        router.push("/AdmHome");
      }
    };

    const editarConta = () => {
      if (todoStore.userLogado?.id) {
        router.push({ name: "editarUsuario", params: { id: todoStore.userLogado.id } });
      }
    };

    const logout = () => {
      todoStore.logout();
      router.push("/login");
    };

    const onScroll = () => {
      state.scrolling = window.scrollY > 50;
    };

    onMounted(() => {
      window.addEventListener("scroll", onScroll);
    });

    onBeforeUnmount(() => {
      window.removeEventListener("scroll", onScroll);
    });

    return {
      todoStore,
      router,
      isDrawOpen,
      scrolling: state.scrolling,
      irPara,
      editarConta,
      logout,
    };
  },
};
</script>

<style scoped>
.fundo-personalizado {
  background-color: #0f0f0f;
}

.v-app-bar {
  transition: background-color 0.3s ease, box-shadow 0.3s ease;
}

a {
  text-decoration: none;
  color: white;
}
</style>
