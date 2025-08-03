<template>
  <section class="services-section">
    <div class="services-container">
      <header class="services-header">
        <h2 class="section-title">What I offer</h2>
      </header>
      <div class="services-grid">
        <ServiceCard
          v-for="service in services"
          :key="service.id"
          :service="service"
        />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import ServiceCard from './ServiceCard.vue';

interface Service {
  id: string;
  title: string;
  description: string;
  iconBg: string;
  iconSrc: string;
  buttons: Array<{
    text: string;
    variant: 'primary' | 'secondary';
  }>;
}

const services: Service[] = [
  {
    id: 'one-on-one',
    title: 'One on one lessons',
    description: 'Receive a fully customized lesson plan focused on your needs, goals, and pace. Build confidence and master English with personal guidance.',
    iconBg: '#faedd9',
    iconSrc: 'https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/ktBUpZ7e1L.png',
    buttons: [
      { text: 'Book', variant: 'primary' },
      { text: 'Learn More', variant: 'secondary' }
    ]
  },
  {
    id: 'group-sessions',
    title: 'Group sessions',
    description: 'Learn with others in an engaging environment. Perfect for improving communication skills, teamwork, and collaboration.',
    iconBg: '#e8eeff',
    iconSrc: 'https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/x0Qb7yBE0X.png',
    buttons: [
      { text: 'Book', variant: 'primary' },
      { text: 'Learn More', variant: 'secondary' }
    ]
  },
  {
    id: 'materials',
    title: 'Ready-made materials',
    description: 'Get access to top-notch materials for independent study, including practice exercises, guides, and tips to boost your skills.',
    iconBg: '#e9f6eb',
    iconSrc: 'https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/Ehsxr2drPv.png',
    buttons: [
      { text: 'Get it now', variant: 'primary' }
    ]
  }
];
</script>

<style scoped>
.services-section {
  @apply flex w-[1440px] pt-[110px] pr-[80px] pb-[110px] pl-[80px] flex-col gap-[10px] items-start shrink-0 flex-nowrap bg-[#fff] relative overflow-hidden z-[51];
}

.services-container {
  @apply flex flex-col gap-[60px] items-center self-stretch shrink-0 flex-nowrap relative z-[52];
}

.services-header {
  @apply w-full text-center;
}

.section-title {
  @apply h-[52px] self-stretch shrink-0 basis-auto font-['Object_Sans'] text-[44px] font-bold leading-[52px] text-[#000] tracking-[-0.88px] relative text-center whitespace-nowrap z-[53] m-0;
}

.services-grid {
  @apply flex h-[500px] gap-[24px] items-center self-stretch shrink-0 flex-nowrap relative z-[54];
}
</style>
