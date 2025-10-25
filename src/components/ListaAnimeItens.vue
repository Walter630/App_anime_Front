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
      <v-slide-group-item v-for="(todo, index) in todos" :key="index">
        <v-card
          :color="modelAlta === index ? 'primary' : 'black'"
          class="ma-1"
          height="280"
          width="190"
          @click="modelAlta = index"
          style="border-radius: 10px; position: relative"
        >
          <v-img
            class="images align-end"
            :src="todo.image ? '/imgs/' + todo.image : '/imgs/default.jpg'"
            height="280"
            @click.stop="goToAnime(todo.id)"
            style="cursor: pointer; border-radius: 10px"
          >
            <div class="titulo-overlay">{{ todo.title }}</div>
          </v-img>

          <div class="d-flex fill-height align-center justify-center">
            <v-scale-transition>
              <v-icon
                v-if="modelAlta === index"
                color="white"
                icon="mdi-close-circle-outline"
                size="48"
                @click.stop="modelAlta = null"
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
      >
        <v-card
          :color="modelMagia === index ? 'primary' : 'black'"
          class="ma-1"
          height="280"
          width="190"
          @click="modelMagia = index"
          style="border-radius: 10px; position: relative"
        >
          <v-img
            class="images align-end"
            :src="todo.image ? '/imgs/' + todo.image : '/imgs/default.jpg'"
            height="280"
            @click.stop="goToAnime(todo.id)"
            style="cursor: pointer; border-radius: 10px"
          >
            <div class="titulo-overlay">{{ todo.title }}</div>
          </v-img>

          <div class="d-flex fill-height align-center justify-center">
            <v-scale-transition>
              <v-icon
                v-if="modelMagia === index"
                color="white"
                icon="mdi-close-circle-outline"
                size="48"
                @click.stop="modelMagia = null"
              ></v-icon>
            </v-scale-transition>
          </div>
        </v-card>
      </v-slide-group-item>
    </v-slide-group>
  </v-sheet>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { useAnimeStore } from '@/stores/animeStore';

const router = useRouter();
const animeStore = useAnimeStore();

const onboarding = ref(0);
const modelAlta = ref<number | null>(null);
const modelMagia = ref<number | null>(null);

const imageList = ref([
  "/imgs/Anime1.jpg",
  "/imgs/anime.jpg",
  "/imgs/anime2.jpg",
  "/imgs/anime3.jpg",
]);

const todos = animeStore.animes;
const filteredTodos = animeStore.animesMagia;

const goToAnime = (id: number) => {
  router.push({ name: "AnimeDetails", params: { id } });
};
</script>
