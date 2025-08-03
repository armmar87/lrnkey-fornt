<template>
  <article :class="['pricing-card', `pricing-card--${plan.variant}`]">
    <div class="pricing-content">
      <header class="pricing-header">
        <h3 class="plan-title">{{ plan.title }}</h3>
      </header>
      <div class="pricing-body">
        <div class="price-section">
          <div class="price-display">
            <span class="price-amount">{{ plan.price }}</span>
            <span v-if="plan.priceUnit" class="price-unit">{{ plan.priceUnit }}</span>
          </div>
          <p class="plan-description">{{ plan.description }}</p>
        </div>
        <button class="pricing-button">{{ plan.buttonText }}</button>
      </div>
    </div>
    <div class="features-divider">
      <hr class="divider-line" />
      <span class="divider-text">{{ plan.id === 'materials' ? 'Topics' : 'Course types' }}</span>
      <hr class="divider-line" />
    </div>
    <div class="features-list">
      <ul class="features-items">
        <li v-for="(feature, index) in plan.features" :key="feature" class="feature-item">
          <span class="feature-number">{{ index + 1 }}</span>
          <span class="feature-text">{{ feature }}</span>
        </li>
      </ul>
      <a href="#" class="learn-more-link">Learn more</a>
    </div>
  </article>
</template>

<script setup lang="ts">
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

defineProps<{
  plan: PricingPlan;
}>();
</script>

<style scoped>
.pricing-card {
  @apply flex w-[410px] pt-[32px] pr-[32px] pb-[32px] pl-[32px] flex-col gap-[10px] items-start self-stretch shrink-0 flex-nowrap bg-[#fff] rounded-[20px] border-solid border border-[rgba(0,0,0,0.1)] relative box-content;
}

.pricing-card--highlighted {
  @apply bg-[#f3f7f7];
}

.pricing-content {
  @apply flex flex-col gap-[48px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.pricing-header {
  @apply w-full;
}

.plan-title {
  @apply h-[29px] shrink-0 basis-auto font-['Object_Sans'] text-[28px] font-bold leading-[28.896px] text-[#000] relative text-left whitespace-nowrap m-0;
}

.pricing-body {
  @apply flex flex-col gap-[24px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.price-section {
  @apply flex flex-col gap-[8px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.price-display {
  @apply flex gap-[8px] items-end self-stretch shrink-0 flex-nowrap relative;
}

.price-amount {
  @apply h-[48px] shrink-0 basis-auto font-['Object_Sans'] text-[40px] font-bold leading-[48px] text-[#15695b] tracking-[-0.8px] relative text-left whitespace-nowrap;
}

.price-unit {
  @apply h-[32px] shrink-0 basis-auto font-['Object_Sans'] text-[20px] font-normal leading-[32px] text-[rgba(0,0,0,0.4)] tracking-[-0.4px] relative text-left whitespace-nowrap;
}

.plan-description {
  @apply flex w-[346px] h-[78px] justify-start items-start self-stretch shrink-0 font-['Object_Sans'] text-[18px] font-normal leading-[26px] text-[rgba(0,0,0,0.7)] relative text-left m-0;
}

.pricing-button {
  @apply flex pt-[16px] pr-[24px] pb-[16px] pl-[24px] gap-[10px] justify-center items-center self-stretch shrink-0 flex-nowrap bg-[#15695b] rounded-[32px] relative font-['Object_Sans'] text-[16px] font-extrabold leading-[24px] text-[#fff] border-none cursor-pointer;
}

.features-divider {
  @apply flex pt-[12px] pr-0 pb-[12px] pl-0 gap-[24px] items-center self-stretch shrink-0 flex-nowrap relative;
}

.divider-line {
  @apply h-px grow shrink-0 basis-0 bg-[rgba(0,0,0,0.1)] border-none;
}

.divider-text {
  @apply flex w-[107px] h-[24px] justify-center items-start shrink-0 basis-auto font-['Object_Sans'] text-[16px] font-normal leading-[24px] text-[rgba(33,35,44,0.6)] relative text-center whitespace-nowrap;
}

.features-list {
  @apply flex flex-col gap-[16px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.features-items {
  @apply flex flex-col items-start self-stretch shrink-0 flex-nowrap relative list-none m-0 p-0;
}

.feature-item {
  @apply flex pt-[12px] pr-[12px] pb-[12px] pl-[12px] gap-[12px] items-center self-stretch shrink-0 flex-nowrap relative;
}

.feature-number {@apply w-[24px] h-[24px] shrink-0 bg-[#15695b] rounded-[100px] relative overflow-hidden text-[#fff] font-['Object_Sans'] text-[16px] font-normal leading-[19px] flex justify-center items-center;
}

.feature-text {
  @apply h-[24px] grow shrink-0 basis-auto font-['Object_Sans'] text-[16px] font-normal leading-[24px] text-[#000] relative text-left whitespace-nowrap;
}

.learn-more-link {
  @apply flex w-[114px] pt-0 pr-[12px] pb-0 pl-[12px] flex-col gap-[2px] items-end shrink-0 flex-nowrap relative h-[24px] font-['Object_Sans'] text-[16px] font-normal leading-[24px] text-[#15695b] no-underline;
}
</style>
