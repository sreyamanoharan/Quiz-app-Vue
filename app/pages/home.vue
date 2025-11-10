<template>
  <div class="main">
    <div v-if="isOpen">
      <p>Your score :{{ score }}</p>
      <button class="btn btn-danger" @click="handleRestart">Try Again</button>
    </div>
    <div v-else>
      <p>Quiz</p>

      <div class="card">
        <div class="card-body">
          <h5 class="card-title">Question no:{{ currentQuest.no }}</h5>
          <p class="card-text">{{ currentQuest.text }}</p>
          <div v-for="opt in currentQuest.options">
            <button
              class="btn btn-outline-primary text-start"
              @click="handleCheck(opt)"
              :style="{ backgroundColor: handleColor(opt) }"
            >
              {{ opt }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref } from "vue";
import { questions } from "~/data";

const data = ref(questions);
const currentQuestion = ref(0);

const selecetedAnswer = ref("");

const currentQuest = ref(data.value[currentQuestion.value]);

const score = ref(0);

const isOpen = ref(false);

watch(
  () => currentQuestion.value,
  () => {
    currentQuest.value = data.value[currentQuestion.value];
  }
);

const handleCheck = (ans) => {
  selecetedAnswer.value = ans;
  if (currentQuest.value.answer == ans) {
    score.value = score.value + 1;
  }
  setTimeout(() => {
    const nextQuest = currentQuestion.value + 1;
    if (nextQuest < data.value.length) {
      currentQuestion.value = nextQuest;
      selecetedAnswer.value = "";
    } else {
      isOpen.value = true;
    }
  }, 1000);
};

const handleColor = (ans) => {
  if (selecetedAnswer.value) {
  if (ans == currentQuest.value.answer) {
      return "green";
    }
   if(ans==selecetedAnswer.value&& selecetedAnswer.value!=currentQuest.value.answer) {
    return 'red'
   }
  }
};

const handleRestart = () => {
  isOpen.value = false;
  currentQuestion.value = 0;
  score.value = 0;
  selecetedAnswer.value = "";
};
</script>

<style>
.btn {
  width: 430px;
  margin-top: 20px;
}
.main {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  margin-top: 150px;
}
</style>
