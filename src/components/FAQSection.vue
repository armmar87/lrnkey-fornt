<template>
  <section class="faq-section">
    <div class="faq-container">
      <header class="faq-header">
        <h2 class="section-title">Frequently Asked Questions</h2>
        <p class="section-description">
          Don't see an answer to your question?<br />
          Send me a message or an email with your question.
        </p>
      </header>
      <div class="faq-list">
        <FAQItem
          v-for="faq in faqs"
          :key="faq.id"
          :faq="faq"
        />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import FAQItem from './FAQItem.vue';

interface FAQ {
  id: string;
  question: string;
  answer?: string;
  isExpanded: boolean;
}

const faqs: FAQ[] = [
  {
    id: 'faq-1',
    question: "What's the difference between a consultation call and a discovery call?",
    answer: "A consultation focuses on specific needs and learning paths, while a discovery call provides a general overview and recommendations.",
    isExpanded: true
  },
  {
    id: 'faq-2',
    question: "Are there guarantees for securing a job after your courses?",
    isExpanded: false
  },
  {
    id: 'faq-3',
    question: "How quick will I reach my goal?",
    isExpanded: false
  },
  {
    id: 'faq-4',
    question: "Can I switch between group classes and one-on-one lessons?",
    isExpanded: false
  }
];
</script>

<style scoped>
.faq-section {
  @apply flex w-[1440px] pt-[80px] pr-[40px] pb-[80px] pl-[40px] flex-col gap-[60px] items-center shrink-0 flex-nowrap bg-[#f3f7f7] relative;
}

.faq-container {
  @apply w-full flex flex-col gap-[60px] items-center;
}

.faq-header {
  @apply flex flex-col gap-[16px] justify-end items-center self-stretch shrink-0 flex-nowrap relative;
}

.section-title {
  @apply flex w-[361px] h-[104px] justify-center items-start shrink-0 font-['Object_Sans'] text-[44px] font-bold leading-[52px] text-[#212121] tracking-[-0.88px] relative text-center m-0;
}

.section-description {
  @apply flex w-[664px] h-[60px] justify-center items-start shrink-0 font-['Object_Sans'] text-[20px] font-normal leading-[30px] text-[rgba(0,0,0,0.7)] relative text-center overflow-hidden m-0;
}

.faq-list {
  @apply flex w-[747px] flex-col gap-[12px] items-start shrink-0 flex-nowrap relative;
}
</style>
