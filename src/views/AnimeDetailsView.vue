<template>
  <v-app-bar :elevation="2" color="black" dark>
    <v-row class="d-flex align-center w-100" no-gutters>
      <v-col cols="auto" class="d-flex align-center">
        <v-btn icon @click="Home">
          <v-icon>mdi-arrow-left-bold-outline</v-icon>
        </v-btn>
        <v-card-title>
          <img src="/LogoYokuso.png" alt="Logo" height="50" style="margin-top: 5px" />
        </v-card-title>
      </v-col>
      <v-col cols="auto" class="d-flex justify-end">
        <v-app-bar-title class="d-none d-md-flex">Yokosu</v-app-bar-title>
      </v-col>
    </v-row>
  </v-app-bar>

  <v-main v-if="anime">
    <v-row class="d-flex align-center row" no-gutters>
      <v-col cols="12" md="4">
        <v-img
          :src="anime.image ? '/imgs/' + anime.image : '/imgs/default.jpg'"
          height="350"
          class="image-overlay"
          cover
        >
          <div class="overlay"></div>
        </v-img>
      </v-col>
      <v-col cols="12" md="8" class="pa-4">
        <v-card-title class="text-h3 title">{{ anime.title }}</v-card-title>
        <v-card-text class="text-body-1 description">{{
          anime.description || "Descrição indisponível."
        }}</v-card-text>
        <v-rating
          :model-value="4.5"
          :length="5"
          :size="38"
          active-color="red"
          half-increments
          readonly
        />
      </v-col>
    </v-row>

    <v-divider class="my-1" color="white"></v-divider>

    <h2 class="text-h5 ml-4 mb-2">Episódios</h2>
    <v-divider class="my-1"></v-divider>

    <v-row dense class="px-4">
      <v-col v-for="(ep, index) in anime.chapters" :key="index" cols="12" class="mb-3">
        <v-card class="pa-2 black-card" elevation="6">
          <v-row>
            <v-col cols="12" md="4">
              <video
                :src="getVideoPath(anime.title, ep.number)"
                controls
                muted
                playsinline
                height="120"
                style="width: 100%; border-radius: 8px"
                @click="expandirVideo($event)"
              >
                Seu navegador não suporta vídeos HTML5.
              </video>
            </v-col>

            <v-col cols="12" md="8">
              <div class="text-white font-weight-bold mb-1">
                Episódio {{ ep.number }}: {{ ep.title }}
                <v-icon
                  v-if="episodiosAssistidos.includes(ep.id)"
                  color="green"
                  class="ml-2"
                >
                  mdi-check-circle
                </v-icon>
              </div>
              <div class="text-grey-lighten-1 mb-2">
                {{ ep.description || "Sem descrição." }}
              </div>

              <div>
                <v-btn
                  v-if="!episodiosAssistidos.includes(ep.id)"
                  @click="marcarComoAssistido(ep, anime.id)"
                  color="primary"
                  variant="text"
                  size="small"
                >
                  <v-icon icon="mdi-content-save-all" class="mr-1"></v-icon>
                  Marcar como assistido
                </v-btn>

                <v-btn
                  v-else
                  @click="desmarcarAssistido(ep.id)"
                  color="red"
                  variant="text"
                  size="small"
                >
                  <v-icon icon="mdi-close-circle" class="mr-1"></v-icon>
                  Desmarcar
                </v-btn>
              </div>
            </v-col>
          </v-row>
        </v-card>
      </v-col>

      <v-col
        v-if="!anime.chapters || anime.chapters.length === 0"
        cols="12"
        class="text-center py-10"
      >
        <v-empty-state
          icon="mdi-video-off-outline"
          title="Nenhum episódio disponível"
          text="Volte mais tarde!"
        ></v-empty-state>
      </v-col>
    </v-row>
  </v-main>

  <v-main v-else>
    <v-empty-state
      icon="mdi-magnify"
      text="Anime não encontrado"
      title="We couldn't find a match."
      style="margin-top: 200px"
    ></v-empty-state>
  </v-main>
</template>

<script>
import { ref, computed } from "vue";
import { useRouter, useRoute } from "vue-router";

export default {
  name: "AnimeDetails",
  setup() {
    const router = useRouter();
    const route = useRoute();

    // 👇 SUA LISTA LOCAL DE ANIMES (COPIADA DO COMPONENTE ANTERIOR)
    const todos = [
      {
        title: "Chainsaw Man",
        description: "anime motoserra",
        image: "chainsaw.jpg",
        id: 1,
        chapters: [
          {
            number: 1,
            title: "Piloto",
            description: "Denji se torna um caçador de demônios.",
            image: "Cap1Chainsaw.jpg",
          },
          {
            number: 2,
            title: "O Desafio",
            description: "Primeira missão perigosa.",
            image: "cap2Chainsaw.jpg",
          },
          {
            number: 3,
            title: "Treinamento",
            description: "Preparação para o próximo nível.",
            image: "cap3Chainsaw.jpg",
          },
        ],
      },
      {
        title: "Jujutsu Kaisen",
        description: "Anime de exorcistas e maldições",
        image: "Jujutsu.jpg",
        id: 2,
        chapters: [
          {
            number: 1,
            title: "Início da Maldição",
            description: "Itadori engole o dedo de Sukuna.",
            image: "jujutsu1.jpg",
          },
        ],
      },
      {
        title: "Dandadan",
        description: "Aventura sobrenatural e cómica",
        image: "dandadan.jpeg",
        id: 3,
        chapters: [
          {
            number: 1,
            title: "Encontro Alienígena",
            description: "Momo e Okarun enfrentam o desconhecido.",
            image: "dandadan1.jpg",
          },
        ],
      },
      {
        title: "Solo Leveling",
        description:
          "Sung Jin-woo, o caçador mais fraco, ganha um sistema que o torna poderoso.",
        image: "soloLeveling.jpg",
        id: 4,
        chapters: [
          {
            number: 1,
            title: "O Mais Fraco",
            description: "Jin-woo entra na dungeon dupla.",
            image: "solo1.jpg",
          },
          {
            number: 2,
            title: "Despertar",
            description: "Ele recebe o sistema misterioso.",
            image: "solo2.jpg",
          },
        ],
      },
      {
        title: "Nanatsu no Taizai",
        description: "Anime do Meliodas e os Sete Pecados Capitais",
        image: "Nanatsu.jpg",
        id: 5,
        chapters: [
          {
            number: 1,
            title: "Reunião dos Pecados",
            description: "Elizabeth procura os cavaleiros.",
            image: "nanatsu1.jpg",
          },
        ],
      },
    ];

    // Estado local para episódios assistidos (persiste enquanto a página estiver aberta)
    const episodiosAssistidos = ref([]);

    // Encontra o anime com base no ID da rota
    const anime = computed(() => {
      return todos.find((todo) => todo.id === Number(route.params.id));
    });

    // Gera caminho do vídeo com base no título do anime e número do episódio
    const getVideoPath = (title, number) => {
      const baseName = title.toLowerCase().replace(/\s+/g, "");
      return `/videos/${baseName}${number}.mp4`;
    };

    // Marca episódio como assistido
    const marcarComoAssistido = (ep, animeId) => {
      const epId = `${animeId}-${ep.number}`;
      ep.id = epId; // adiciona id temporário no objeto
      if (!episodiosAssistidos.value.includes(epId)) {
        episodiosAssistidos.value.push(epId);
      }
    };

    // Desmarca episódio
    const desmarcarAssistido = (epId) => {
      episodiosAssistidos.value = episodiosAssistidos.value.filter((id) => id !== epId);
    };

    // Expande vídeo em fullscreen
    const expandirVideo = (event) => {
      const video = event.target;
      if (video.paused) video.play();

      if (video.requestFullscreen) {
        video.requestFullscreen();
      } else if (video.webkitRequestFullscreen) {
        video.webkitRequestFullscreen();
      } else if (video.msRequestFullscreen) {
        video.msRequestFullscreen();
      }
    };

    const Home = () => {
      router.push("/home");
    };

    return {
      anime,
      Home,
      getVideoPath,
      expandirVideo,
      marcarComoAssistido,
      desmarcarAssistido,
      episodiosAssistidos,
    };
  },
};
</script>

<style scoped>
.image-overlay {
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  transition: transform 0.3s ease-in-out;
}

.image-overlay:hover {
  transform: scale(1.05);
  cursor: pointer;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.7));
  z-index: 1;
}

.row {
  background-color: rgba(0, 0, 0, 0.767);
}

.title {
  color: white;
}

.description {
  color: white;
}

.black-card {
  background-color: #121212;
  border-radius: 12px;
  transition: transform 0.2s ease-in-out;
}

.black-card:hover {
  transform: scale(1.01);
}
</style>
