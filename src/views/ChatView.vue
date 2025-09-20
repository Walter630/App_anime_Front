<template>
  <v-container>
    <v-card class="pa-4" height="500px" rounded="lg" elevation="8">
      <v-card-title class="text-h6">💬 Chat da Comunidade</v-card-title>

      <!-- Área de mensagens -->
      <v-divider class="mb-4"></v-divider>

      <div
        ref="chatContainer"
        class="overflow-y-auto mb-4 pa-2"
        style="max-height: 300px; background-color: #f5f5f5; border-radius: 8px"
      >
        <div
          v-for="msg in messages"
          :key="msg.id"
          :class="[
            'mb-3 pa-3 rounded-lg',
            msg.isUser ? 'bg-blue-lighten-4 ml-auto' : 'bg-grey-lighten-3',
          ]"
          style="max-width: 80%"
        >
          <div class="d-flex justify-space-between align-center mb-1">
            <span class="font-weight-bold text-caption">
              {{ msg.isUser ? "Você" : msg.author }}
            </span>
            <span class="text-caption text-grey">{{ msg.time }}</span>
          </div>
          <div>{{ msg.content }}</div>
        </div>
      </div>

      <!-- Campo de entrada -->
      <v-text-field
        v-model="message"
        label="Digite sua mensagem..."
        variant="outlined"
        @keyup.enter="sendMessage"
        clearable
        :disabled="!isConnected"
        hide-details
        class="mb-2"
      ></v-text-field>

      <div class="d-flex justify-space-between align-center">
        <v-chip v-if="!isConnected" color="red" size="small">Offline</v-chip>
        <v-spacer></v-spacer>
        <v-btn
          @click="sendMessage"
          color="primary"
          :disabled="!message.trim() || !isConnected"
          prepend-icon="mdi-send"
        >
          Enviar
        </v-btn>
      </div>
    </v-card>
  </v-container>
</template>

<script setup>
import { ref, onMounted, nextTick } from "vue";

// Estado local
const message = ref("");
const messages = ref([]);
const isConnected = ref(true); // Simulando conexão ativa

// Simular respostas automáticas (opcional)
const autoResponses = [
  "Que legal! Também adoro esse anime!",
  "Qual seu personagem favorito?",
  "Já assistiu a segunda temporada?",
  "Recomendo muito esse episódio!",
  "Concordo totalmente!",
];

// Função para enviar mensagem
const sendMessage = () => {
  if (!message.value.trim()) return;

  const newMessage = {
    id: Date.now(),
    content: message.value.trim(),
    author: "Você",
    isUser: true,
    time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" }),
  };

  messages.value.push(newMessage);
  message.value = "";

  // Rolar para o final
  nextTick(() => {
    const container = document.querySelector(".overflow-y-auto");
    if (container) {
      container.scrollTop = container.scrollHeight;
    }
  });

  // Simular resposta automática após 1 segundo (opcional)
  setTimeout(() => {
    const randomResponse =
      autoResponses[Math.floor(Math.random() * autoResponses.length)];
    messages.value.push({
      id: Date.now() + 1,
      content: randomResponse,
      author: "AnimeLover",
      isUser: false,
      time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" }),
    });

    // Rolar novamente
    nextTick(() => {
      const container = document.querySelector(".overflow-y-auto");
      if (container) {
        container.scrollTop = container.scrollHeight;
      }
    });
  }, 1000);
};

// Inicializar com algumas mensagens de exemplo
onMounted(() => {
  messages.value = [
    {
      id: 1,
      content: "Olá! Bem-vindo ao chat da Yokosu!",
      author: "Sistema",
      isUser: false,
      time: "10:00",
    },
    {
      id: 2,
      content: "Qual seu anime favorito?",
      author: "OtakuMaster",
      isUser: false,
      time: "10:01",
    },
  ];
});
</script>

<style scoped>
.bg-blue-lighten-4 {
  background-color: #bbdefb !important;
  border-top-right-radius: 0 !important;
}

.bg-grey-lighten-3 {
  background-color: #e0e0e0 !important;
  border-top-left-radius: 0 !important;
}
</style>
<template>
  <v-container>
    <v-card class="pa-4" height="500px" rounded="lg" elevation="8">
      <v-card-title class="text-h6">💬 Chat da Comunidade</v-card-title>

      <!-- Área de mensagens -->
      <v-divider class="mb-4"></v-divider>

      <div
        ref="chatContainer"
        class="overflow-y-auto mb-4 pa-2"
        style="max-height: 300px; background-color: #f5f5f5; border-radius: 8px"
      >
        <div
          v-for="msg in messages"
          :key="msg.id"
          :class="[
            'mb-3 pa-3 rounded-lg',
            msg.isUser ? 'bg-blue-lighten-4 ml-auto' : 'bg-grey-lighten-3',
          ]"
          style="max-width: 80%"
        >
          <div class="d-flex justify-space-between align-center mb-1">
            <span class="font-weight-bold text-caption">
              {{ msg.isUser ? "Você" : msg.author }}
            </span>
            <span class="text-caption text-grey">{{ msg.time }}</span>
          </div>
          <div>{{ msg.content }}</div>
        </div>
      </div>

      <!-- Campo de entrada -->
      <v-text-field
        v-model="message"
        label="Digite sua mensagem..."
        variant="outlined"
        @keyup.enter="sendMessage"
        clearable
        :disabled="!isConnected"
        hide-details
        class="mb-2"
      ></v-text-field>

      <div class="d-flex justify-space-between align-center">
        <v-chip v-if="!isConnected" color="red" size="small">Offline</v-chip>
        <v-spacer></v-spacer>
        <v-btn
          @click="sendMessage"
          color="primary"
          :disabled="!message.trim() || !isConnected"
          prepend-icon="mdi-send"
        >
          Enviar
        </v-btn>
      </div>
    </v-card>
  </v-container>
</template>
