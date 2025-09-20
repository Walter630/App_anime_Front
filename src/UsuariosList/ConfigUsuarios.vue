<template>
  <v-app-bar flat height="250" class="pa-0" style="overflow: hidden; position: relative">
    <v-img :src="imagemAleatoria" cover height="250">
      <v-container
        class="fill-height d-flex flex-column justify-end"
        style="background: rgba(0, 0, 0, 0.4)"
      >
        <!-- Botão no topo -->
        <v-btn
          class="ma-2"
          size="small"
          color="primary"
          variant="tonal"
          style="position: absolute; top: 10px; right: 10px"
          @click="alterarCapa"
        >
          Alterar capa
        </v-btn>

        <!-- Linha com avatar, nome e botão -->
        <v-row align="center" class="ma-2">
          <v-col cols="auto">
            <v-avatar size="100" :image="avatarUsuario"></v-avatar>
          </v-col>
          <v-col>
            <div class="d-flex align-center">
              <h2 class="text-white mr-2">
                {{ todoStore.userLogado?.nome || "Usuário não logado" }}
              </h2>
              <v-btn
                icon="mdi-pencil"
                size="small"
                variant="text"
                class="text-white"
              ></v-btn>
            </div>
            <div class="text-grey-lighten-1">
              {{ todoStore.userLogado?.email || "" }}
            </div>
          </v-col>
        </v-row>
      </v-container>
    </v-img>
  </v-app-bar>

  <v-container>
    <main style="margin-top: 40px">
      <v-row class="text-center mb-6">
        <!-- Menu dropdown com resumo -->
        <v-col cols="12" class="d-flex justify-center">
          <v-menu location="bottom">
            <template v-slot:activator="{ props }">
              <v-btn color="primary" v-bind="props" prepend-icon="mdi-playlist-play">
                Resumo da conta
              </v-btn>
            </template>
            <v-card class="pa-4" min-width="300">
              <div class="text-h6 mb-4">📊 Resumo</div>
              <v-list>
                <v-list-item>
                  <v-list-item-title>Animes assistidos</v-list-item-title>
                  <v-list-item-subtitle
                    >{{ totalAnimesAssistidos }} animes</v-list-item-subtitle
                  >
                </v-list-item>
                <v-list-item>
                  <v-list-item-title>Episódios assistidos</v-list-item-title>
                  <v-list-item-subtitle
                    >{{ totalEpisodiosAssistidos }} episódios</v-list-item-subtitle
                  >
                </v-list-item>
                <v-list-item>
                  <v-list-item-title>Horas assistidas</v-list-item-title>
                  <v-list-item-subtitle
                    >{{ horasAssistidas }}h (simulado)</v-list-item-subtitle
                  >
                </v-list-item>
                <v-list-item>
                  <v-list-item-title>Favoritos</v-list-item-title>
                  <v-list-item-subtitle>{{ totalFavoritos }} animes</v-list-item-subtitle>
                </v-list-item>
              </v-list>
            </v-card>
          </v-menu>
        </v-col>
      </v-row>

      <v-divider class="mb-6"></v-divider>

      <h2 class="text-h5 mb-4">📺 Seus Animes Assistidos</h2>

      <v-expansion-panels multiple class="mb-6">
        <v-expansion-panel
          v-for="(dados, nomeAnime) in episodiosAgrupados"
          :key="nomeAnime"
          rounded="lg"
          class="mb-2"
        >
          <v-expansion-panel-title>
            {{ nomeAnime }}
            <template v-slot:actions>
              <v-chip size="small" color="green" class="ml-2" variant="tonal">
                {{ dados.total }} episódios
              </v-chip>
            </template>
          </v-expansion-panel-title>
          <v-expansion-panel-text>
            <v-list>
              <v-list-item
                v-for="(ep, index) in dados.episodios"
                :key="index"
                class="border"
              >
                <v-list-item-title class="font-weight-medium">
                  Ep. {{ ep.number || ep.episodios }}: {{ ep.title }}
                </v-list-item-title>
                <v-list-item-subtitle>
                  {{ ep.description || "Sem descrição" }}
                </v-list-item-subtitle>
              </v-list-item>
            </v-list>
          </v-expansion-panel-text>
        </v-expansion-panel>
      </v-expansion-panels>

      <v-divider class="my-6"></v-divider>

      <div class="text-center">
        <v-btn color="error" @click="sair" prepend-icon="mdi-logout">
          Sair da conta
        </v-btn>
      </div>
    </main>
  </v-container>
</template>

<script>
import { useTodoStore } from "@/stores/todoStore";
import { computed, ref } from "vue";
import { useRouter } from "vue-router";

export default {
  name: "PerfilUsuario",
  setup() {
    const todoStore = useTodoStore();
    const router = useRouter();

    // Imagens de fundo aleatórias
    const carrosel = [
      "/imgs/anime1.jpg",
      "/imgs/anime2.jpg",
      "/imgs/anime3.jpg",
      "/imgs/hellsParadise.jpg",
    ];
    const imagemAleatoria = ref(carrosel[Math.floor(Math.random() * carrosel.length)]);

    // Avatar do usuário (fallback)
    const avatarUsuario = computed(() => {
      return todoStore.userLogado?.avatar || "/imgs/default-avatar.jpg";
    });

    // Agrupa episódios assistidos por nome do anime
    const episodiosAgrupados = computed(() => {
      const agrupado = {};

      const episodios = todoStore.userLogado?.episodiosAssistidos || [];

      for (const ep of episodios) {
        const nome = ep.name || "Desconhecido";
        if (!agrupado[nome]) {
          agrupado[nome] = {
            total: 0,
            episodios: [],
          };
        }
        agrupado[nome].total += 1;
        agrupado[nome].episodios.push(ep);
      }

      return agrupado;
    });

    // Contadores
    const totalAnimesAssistidos = computed(
      () => Object.keys(episodiosAgrupados.value).length
    );
    const totalEpisodiosAssistidos = computed(
      () => todoStore.userLogado?.episodiosAssistidos?.length || 0
    );
    const totalFavoritos = computed(() => todoStore.userLogado?.favoritos?.length || 0);
    const horasAssistidas = computed(() =>
      Math.floor(totalEpisodiosAssistidos.value * 0.3)
    ); // 18min por ep

    // Ações
    const alterarCapa = () => {
      alert("Função de alterar capa ainda não implementada.");
    };

    const sair = () => {
      todoStore.logout();
      router.push("/login");
    };

    return {
      todoStore,
      imagemAleatoria,
      avatarUsuario,
      episodiosAgrupados,
      totalAnimesAssistidos,
      totalEpisodiosAssistidos,
      totalFavoritos,
      horasAssistidas,
      alterarCapa,
      sair,
    };
  },
};
</script>

<style scoped>
.btn {
  transition: all 0.3s ease;
}
.btn:hover {
  background-color: #b71c1c;
}

.v-expansion-panel-title {
  font-weight: bold;
}
</style>
