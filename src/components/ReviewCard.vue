<template>
  <article class="review-card">
    <div class="review-content">
      <header class="review-header">
        <div class="rating-stars">
          <span
            v-for="star in 5"
            :key="star"
            class="star"
            :class="{ 'star--filled': star <= review.rating }"
          >
            ★
          </span>
        </div>
        <blockquote class="review-text">{{ review.content }}</blockquote>
      </header>
      <footer class="review-footer">
        <cite class="review-author">{{ review.author }}</cite>
      </footer>
    </div>
  </article>
</template>

<script setup lang="ts">
interface Review {
  id: string;
  rating: number;
  content: string;
  author: string;
}

defineProps<{
  review: Review;
}>();
</script>

<style scoped>
.review-card {
  @apply flex pt-[32px] pr-[32px] pb-[32px] pl-[32px] flex-col gap-[10px] items-start self-stretch grow shrink-0 basis-0 flex-nowrap bg-[#fff] rounded-[20px] relative shadow-[0_20px_40px_0_rgba(6,52,45,0.04)];
}

.review-content {
  @apply flex flex-col justify-between items-start self-stretch grow shrink-0 basis-0 flex-nowrap relative;
}

.review-header {
  @apply flex flex-col gap-[24px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.rating-stars {
  @apply flex w-[136px] gap-[4px] justify-center items-center shrink-0 flex-nowrap relative;
}

.star {
  @apply w-[24px] h-[24px] text-[24px] text-[#ddd] flex items-center justify-center;
}

.star--filled {
  @apply text-[#ffd700];
}

.review-text {
  @apply flex justify-start items-start self-stretch shrink-0 font-['Object_Sans'] text-[18px] font-normal leading-[28px] text-[#000] relative text-left m-0;
}

.review-footer {
  @apply flex flex-col gap-[12px] justify-center items-start shrink-0 flex-nowrap relative;
}

.review-author {
  @apply h-[30px] shrink-0 basis-auto font-['Object_Sans'] text-[20px] font-bold leading-[30px] text-[#000] relative text-left whitespace-nowrap not-italic;
}
</style>
