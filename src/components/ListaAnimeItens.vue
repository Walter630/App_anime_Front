<template>
  <br />
  <v-window v-model="onboarding" show-arrows="hover" style="margin-top: 40px">
    <v-window-item v-for="(image, n) in imageList" :key="`card-${n}`">
      <v-card
        class="d-flex align-center justify-center"
        elevation="4"
        height="450"
        color="black"
        dark
      >
        <v-img class="img align-end" :src="image" cover>
          <div class="text-overlay">
            {{ todos[n]?.title || "Título indisponível" }}
          </div>
        </v-img>
      </v-card>
    </v-window-item>
  </v-window>
  <br /><br />
  <v-card-title class="text-h4 title">
    <v-icon color="red">mdi-fire</v-icon> Animes em Alta
    <v-icon color="red">mdi-fire</v-icon>
  </v-card-title>
  <v-sheet class="mx-auto fundo" elevation="8" max-width="2000">
    <v-slide-group v-model="modelAlta" class="pa-4" center-active show-arrows>
      <v-slide-group-item
        v-for="(todo, index) in todos"
        :key="index"
        v-slot="{ isSelected, toggle }"
      >
        <v-card
          :color="isSelected ? 'primary' : 'black'"
          class="ma-1"
          height="280"
          width="190"
          @click="toggle"
          style="border-radius: 10px; position: relative"
        >
          <v-img
            class="images align-end"
            :src="todo.image ? '/imgs/' + todo.image : '/imgs/default.jpg'"
            height="280"
            @click.stop="goToAnime(todo.id)"
            style="cursor: pointer; border-radius: 10px"
          >
            <div class="titulo-overlay">
              {{ todo.title }}
            </div>
          </v-img>
          <div class="d-flex fill-height align-center justify-center">
            <v-scale-transition>
              <v-icon
                v-if="isSelected"
                color="white"
                icon="mdi-close-circle-outline"
                size="48"
                @click.stop
              ></v-icon>
            </v-scale-transition>
          </div>
        </v-card>
      </v-slide-group-item>
    </v-slide-group>
  </v-sheet>

  <v-container fluid class="pa-0 image-overlay">
    <v-row
      no-gutters
      class="fill-height d-flex align-center justify-center text-center text-red"
    >
      <v-col cols="12" md="6">
        <h1 class="text-h3 font-weight-bold mb-4">Gostou dos nossos conteúdos?</h1>
        <p class="text-subtitle-1">We know you'll love these</p>
      </v-col>
    </v-row>
  </v-container>

  <v-card-title class="text-h4 title">
    <v-icon color="red">mdi-fire</v-icon> Animes Magia
    <v-icon color="red">mdi-fire</v-icon>
  </v-card-title>
  <v-sheet class="mx-auto fundo" elevation="8" max-width="2000">
    <v-slide-group v-model="modelMagia" class="pa-4" center-active show-arrows>
      <v-slide-group-item
        v-for="(todo, index) in filteredTodos"
        :key="`magia-${index}`"
        v-slot="{ isSelected, toggle }"
      >
        <v-card
          :color="isSelected ? 'primary' : 'black'"
          class="ma-1"
          height="280"
          width="190"
          @click="toggle"
          style="border-radius: 10px; position: relative"
        >
          <v-img
            class="images align-end"
            :src="todo.image ? '/imgs/' + todo.image : '/imgs/default.jpg'"
            height="280"
            @click.stop="goToAnime(todo.id)"
            style="cursor: pointer; border-radius: 10px"
          >
            <div class="titulo-overlay">
              {{ todo.title }}
            </div>
          </v-img>
          <div class="d-flex fill-height align-center justify-center">
            <v-scale-transition>
              <v-icon
                v-if="isSelected"
                color="white"
                icon="mdi-close-circle-outline"
                size="48"
                @click.stop
              ></v-icon>
            </v-scale-transition>
          </div>
        </v-card>
      </v-slide-group-item>
    </v-slide-group>
  </v-sheet>
</template>

<script>
import { ref, computed } from "vue";
import { useRouter } from "vue-router";

export default {
  name: "TodoList",
  setup() {
    const router = useRouter();

    const onboarding = ref(0);
    const modelAlta = ref(null);
    const modelMagia = ref(null);

    const todos = ref([
      {
        title: "Chainsaw Man",
        description: "anime motoserra",
        image: "chainsaw.jpg",
        id: 1,
        categoria: ["ação", "terror", "magia"],
        chapters: [
          {
            number: 1,
            title: "Piloto",
            description: "Uma masmorra",
            image: "Cap1Chainsaw.jpg",
          },
          {
            number: 2,
            title: "'O Desafio'",
            description: "'Naruto enfrenta Sasuke.'",
            image: "cap2Chainsaw.jpg",
          },
        ],
      },
      {
        title: "Jujutsu Kaisen",
        description: "Anime de exorcistas e maldições",
        image: "Jujutsu.jpg",
        id: 2,
        categoria: ["ação", "sobrenatural", "magia"],
      },
      {
        title: "Dandadan",
        description: "Aventura sobrenatural e cómica",
        image: "dandadan.jpeg",
        id: 3,
        categoria: ["comédia", "sobrenatural", "magia"],
      },
      {
        title: "Solo Leveling",
        description:
          "Sung Jin-woo, o caçador mais fraco, ganha um sistema que o torna poderoso.",
        image: "soloLeveling.jpg",
        id: 4,
        categoria: ["ação", "fantasia", "magia"],
      },
      {
        title: "Nanatsu no Taizai",
        description: "Anime do Meliodas e os Sete Pecados Capitais",
        image: "Nanatsu.jpg",
        id: 5,
        categoria: ["ação", "aventura", "magia"],
        chapters: [
          {
            number: 1,
            title: "Piloto",
            description: "Uma masmorra",
            image: "cap1Nanatsu.jpg",
          },
        ],
      },
    ]);

    const imageList = ref([
      "/imgs/janela1.jpg",
      "/imgs/janela2.jpeg",
      "/imgs/janela3One.jpg",
      "/imgs/janela4.jpg",
    ]);

    // Filtrando os animes da categoria 'magia'
    const filteredTodos = computed(() => {
      return todos.value.filter((todo) => todo.categoria?.includes("magia"));
    });

    const goToAnime = (id) => {
      router.push({ name: "AnimeDetails", params: { id } });
    };

    return {
      onboarding,
      imageList,
      todos,
      filteredTodos,
      modelAlta,
      modelMagia,
      goToAnime,
    };
  },
};
</script>

<style scoped>
/* Aplicando transição suave na troca de imagem de fundo */
.images {
  transition: transform 0.3s ease-in-out;
  border-radius: 10px;
}
.images:hover {
  transform: scale(1.08); /* aumenta 5% */
  cursor: pointer;
}

.img {
  width: 100%;
  max-width: 2000px;
  height: auto;
  transition: transform 0.3s ease-in-out;
  box-shadow: 0px 4px 20px rgba(255, 255, 255, 0.3);
  border-radius: 8px;
  display: block;
  margin: 0 auto;
  position: relative;
}

.text-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(0, 0, 0, 0.6);
  color: white;
  padding: 8px 16px;
  font-size: 1.2rem;
  font-weight: bold;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.8);
}

.titulo-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 8px;
  font-size: 0.9rem;
  font-weight: bold;
  text-align: center;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.8);
}

/* Responsividade extra para celulares */
@media (max-width: 600px) {
  .img {
    max-width: 100%;
    height: 180px;
    box-shadow: 0px 2px 10px rgba(255, 255, 255, 0.2);
  }
}

.img:hover {
  transform: scale(1.08);
  cursor: pointer;
  box-shadow: 0px 6px 25px rgba(255, 255, 255, 0.5);
}

h2 {
  color: white;
}

.title {
  color: white;
}

.fundo {
  background-color: rgba(15, 15, 15, 0.1);
}

.image-overlay {
  background-image: url("/imgs/hellsParadise.jpg");
  background-size: cover;
  background-position: center;
  min-height: 500px;
  box-shadow: 2px 6px 25px rgba(192, 0, 0, 0.836);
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
</style>
