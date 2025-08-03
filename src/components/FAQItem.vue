<template>
  <article class="faq-item">
    <button class="faq-question" @click="toggleExpanded" :aria-expanded="faq.isExpanded">
      <h3 class="question-text">{{ faq.question }}</h3>
      <div class="expand-icon">
        <span class="icon" :class="{ 'icon--expanded': faq.isExpanded }">
          {{ faq.isExpanded ? '−' : '+' }}
        </span>
      </div>
    </button>
    <div v-if="faq.answer && faq.isExpanded" class="faq-answer">
      <p class="answer-text">{{ faq.answer }}</p>
    </div>
  </article>
</template>

<script setup lang="ts">
interface FAQ {
  id: string;
  question: string;
  answer?: string;
  isExpanded: boolean;
}

defineProps<{
  faq: FAQ;
}>();

const toggleExpanded = () => {
  // In a real implementation, this would emit an event to the parent
  console.log('Toggle FAQ item');
};
</script>

<style scoped>
.faq-item {
  @apply flex w-[747px] pt-[24px] pr-[24px] pb-[24px] pl-[24px] flex-col gap-[10px] items-start shrink-0 flex-nowrap bg-[#fff] rounded-[16px] relative shadow-[0_20px_40px_0_rgba(6,52,45,0.04)];
}

.faq-question {
  @apply flex gap-[32px] items-center self-stretch shrink-0 flex-nowrap relative w-full bg-transparent border-none cursor-pointer text-left;
}

.question-text {
  @apply grow shrink-0 basis-0 font-['Object_Sans'] text-[20px] font-bold leading-[30px] text-[#000] relative text-left m-0;
}

.expand-icon {
  @apply flex w-[40px] pt-[12px] pr-[12px] pb-[12px] pl-[12px] gap-[4px] justify-center items-center shrink-0 flex-nowrap bg-[rgba(21,105,91,0.15)] rounded-[32px] relative;
}

.icon {
  @apply w-[16px] h-[16px] shrink-0 flex items-center justify-center text-[#15695b] font-bold text-[16px];
}

.faq-answer {
  @apply w-full;
}

.answer-text {
  @apply flex w-[699px] h-[48px] justify-start items-start self-stretch shrink-0 font-['Object_Sans'] text-[16px] font-normal leading-[24px] text-[rgba(0,0,0,0.7)] relative text-left m-0;
}
</style>
