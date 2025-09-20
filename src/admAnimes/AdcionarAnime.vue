<template>
  <main class="pa-4">
    <v-btn color="green" dark @click="dialog = true" prepend-icon="mdi-plus" class="mb-6">
      Adicionar Anime
    </v-btn>

    <v-dialog v-model="dialog" persistent max-width="500px">
      <v-card class="pa-6" color="black" dark>
        <v-card-title class="text-h5 mb-4">
          <v-icon icon="mdi-plus" class="mr-2"></v-icon>
          Adicionar Novo Anime
        </v-card-title>

        <v-form @submit.prevent="confirmar">
          <v-text-field
            v-model="image"
            label="URL da Imagem"
            placeholder="https://exemplo.com/imagem.jpg"
            variant="outlined"
            :error-messages="imageError"
            class="mb-4"
            @input="clearImageError"
          ></v-text-field>

          <v-text-field
            v-model="title"
            label="Título"
            placeholder="Ex: Naruto, One Piece..."
            variant="outlined"
            :error-messages="titleError"
            class="mb-4"
            @input="clearTitleError"
          ></v-text-field>

          <v-text-field
            v-model="description"
            label="Descrição"
            placeholder="Descreva o anime..."
            variant="outlined"
            class="mb-4"
            multiline
            rows="3"
          ></v-text-field>

          <v-text-field
            v-model="categoria"
            label="Categoria"
            placeholder="Ação, Romance, Magia, Hentai..."
            variant="outlined"
            class="mb-6"
          ></v-text-field>

          <v-card-actions class="d-flex justify-space-between">
            <v-btn color="error" variant="tonal" @click="cancelar">
              <v-icon icon="mdi-close" class="mr-1"></v-icon>
              Cancelar
            </v-btn>
            <v-btn color="success" variant="tonal" type="submit" :loading="loading">
              <v-icon icon="mdi-check" class="mr-1"></v-icon>
              Confirmar
            </v-btn>
          </v-card-actions>
        </v-form>
      </v-card>
    </v-dialog>

    <v-snackbar v-model="snackbar" color="success" location="top">
      {{ snackbarMessage }}
    </v-snackbar>
  </main>
</template>

<script>
import { ref } from "vue";
import { useTodoStore } from "@/stores/todoStore";

export default {
  name: "AdicionarAnime",
  setup() {
    const todoStore = useTodoStore();
    const dialog = ref(false);
    const title = ref("");
    const description = ref("");
    const categoria = ref("");
    const image = ref("");

    const titleError = ref("");
    const imageError = ref("");
    const loading = ref(false);
    const snackbar = ref(false);
    const snackbarMessage = ref("");

    const clearTitleError = () => {
      titleError.value = "";
    };

    const clearImageError = () => {
      imageError.value = "";
    };

    const confirmar = () => {
      titleError.value = "";
      imageError.value = "";

      if (!title.value.trim()) {
        titleError.value = "O título é obrigatório.";
        return;
      }

      if (!image.value) {
        imageError.value = "A URL da imagem é obrigatória.";
        return;
      }

      loading.value = true;

      // Simula delay de salvamento
      setTimeout(() => {
        const novoAnime = {
          id: Date.now(), // Gera ID único
          title: title.value.trim(),
          description: description.value.trim(),
          image: image.value.trim(),
          categoria: categoria.value
            .trim()
            .split(",")
            .map((c) => c.trim()), // Transforma em array
          chapters: [], // Inicia sem episódios
        };

        todoStore.addTodo(novoAnime);

        snackbarMessage.value = "✅ Anime adicionado com sucesso!";
        snackbar.value = true;

        limpar();
        dialog.value = false;
        loading.value = false;
      }, 800);
    };

    const limpar = () => {
      title.value = "";
      description.value = "";
      image.value = "";
      categoria.value = "";
    };

    const cancelar = () => {
      limpar();
      dialog.value = false;
    };

    return {
      dialog,
      title,
      description,
      categoria,
      image,
      confirmar,
      cancelar,
      titleError,
      imageError,
      loading,
      snackbar,
      snackbarMessage,
    };
  },
};
</script>

<style scoped>
.v-card {
  background-color: #121212;
  border-radius: 12px;
}

.v-btn {
  text-transform: none;
}
</style>
