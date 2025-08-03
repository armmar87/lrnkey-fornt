<template>
  <section class="reviews-section">
    <div class="reviews-container">
      <header class="reviews-header">
        <h2 class="section-title">Recent reviews</h2>
      </header>
      <div class="reviews-grid">
        <ReviewCard
          v-for="review in reviews"
          :key="review.id"
          :review="review"
        />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import ReviewCard from './ReviewCard.vue';

interface Review {
  id: string;
  rating: number;
  content: string;
  author: string;
}

const reviews: Review[] = [
  {
    id: 'review-1',
    rating: 5,
    content: "Working with this Teacher has been a transformative experience. Her personalized approach makes learning feel natural and effective!",
    author: 'Scott DeFellipo'
  },
  {
    id: 'review-2',
    rating: 5,
    content: "Thanks to this Teacher, I've gained the confidence to speak English fluently in both professional and casual settings. Her lessons are engaging and incredibly effective!",
    author: 'Emily Carter'
  },
  {
    id: 'review-3',
    rating: 5,
    content: "I never thought learning English could be this enjoyable! The teacher breaks down complex concepts into simple, relatable steps. Highly recommended!",
    author: 'Alex Johnson'
  }
];
</script>

<style scoped>
.reviews-section {
  @apply flex w-[1440px] h-[810px] pt-[100px] pr-[80px] pb-[100px] pl-[80px] flex-col gap-[60px] justify-center items-center shrink-0 flex-nowrap bg-[#f3f7f7] relative;
}

.reviews-container {
  @apply w-full h-full flex flex-col gap-[60px] items-center;
}

.reviews-header {
  @apply w-full text-center;
}

.section-title {
  @apply flex w-[331px] h-[52px] justify-center items-start shrink-0 basis-auto font-['Object_Sans'] text-[44px] font-bold leading-[52px] text-[#000] tracking-[-0.88px] relative text-center whitespace-nowrap m-0 mx-auto;
}

.reviews-grid {
  @apply flex gap-[24px] items-start self-stretch grow shrink-0 basis-0 flex-nowrap relative;
}
</style>
