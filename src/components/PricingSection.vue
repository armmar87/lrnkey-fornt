<template>
  <section class="pricing-section">
    <div class="pricing-container">
      <header class="pricing-header">
        <h2 class="section-title">Discover your perfect price</h2>
        <p class="section-description">
          Find the perfect plan to match your learning style, goals, and
          budget with our flexible pricing options.
        </p>
      </header>
      <div class="pricing-grid">
        <PricingCard
          v-for="plan in pricingPlans"
          :key="plan.id"
          :plan="plan"
        />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import PricingCard from './PricingCard.vue';

interface PricingPlan {
  id: string;
  title: string;
  price: string;
  priceUnit?: string;
  description: string;
  features: string[];
  buttonText: string;
  variant: 'default' | 'highlighted';
}

const pricingPlans: PricingPlan[] = [
  {
    id: 'group-course',
    title: 'Group course',
    price: 'From 25$',
    description: 'Join a dynamic learning experience in a group setting. Build your skills while interacting with like-minded learners.',
    features: ['Functional English Learning', 'Conversational English', 'Exam Prep'],
    buttonText: 'Get it now',
    variant: 'default'
  },
  {
    id: 'one-on-one',
    title: 'One on one lesson',
    price: 'From 15$',
    priceUnit: 'per hour',
    description: 'Focused, personalized sessions designed around your unique learning style and objectives.',
    features: ['Functional English Learning', 'Conversational English', 'Exam Prep'],
    buttonText: 'Get it now',
    variant: 'default'
  },
  {
    id: 'materials',
    title: 'Ready-made materials',
    price: 'From 2$',
    priceUnit: 'per 1 item',
    description: 'Access high-quality study materials to strengthen your English skills independently at your convenience.',
    features: ['Functional English Learning', 'Conversational English', 'Exam Prep'],
    buttonText: 'View more',
    variant: 'highlighted'
  }
];
</script>

<style scoped>
.pricing-section {
  @apply flex w-[1440px] pt-[110px] pr-[80px] pb-[110px] pl-[80px] flex-col gap-[10px] items-start shrink-0 flex-nowrap bg-[#fff] relative overflow-hidden;
}

.pricing-container {
  @apply flex flex-col gap-[60px] items-center self-stretch shrink-0 flex-nowrap relative;
}

.pricing-header {
  @apply flex flex-col gap-[24px] items-center self-stretch shrink-0 flex-nowrap relative;
}

.section-title {
  @apply h-[52px] self-stretch shrink-0 basis-auto font-['Object_Sans'] text-[44px] font-bold leading-[52px] text-[#000] tracking-[-0.88px] relative text-center whitespace-nowrap m-0;
}

.section-description {
  @apply flex w-[706px] h-[60px] justify-center items-start shrink-0 font-['Object_Sans'] text-[20px] font-normal leading-[30px] text-[rgba(0,0,0,0.7)] relative text-center m-0;
}

.pricing-grid {
  @apply flex gap-[24px] items-start self-stretch shrink-0 flex-nowrap relative;
}
</style>
