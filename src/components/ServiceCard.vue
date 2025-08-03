<template>
  <article class="service-card">
    <div class="service-content">
      <header class="service-header">
        <div class="service-icon" :style="{ backgroundColor: service.iconBg }">
          <img :src="service.iconSrc" :alt="`${service.title} icon`" class="icon-image" />
        </div>
        <h3 class="service-title">{{ service.title }}</h3>
      </header>
      <div class="service-body">
        <p class="service-description">{{ service.description }}</p>
        <div class="service-actions">
          <button
            v-for="button in service.buttons"
            :key="button.text"
            :class="['action-button', `action-button--${button.variant}`]"
          >
            {{ button.text }}
          </button>
        </div>
      </div>
    </div>
  </article>
</template>

<script setup lang="ts">
interface ServiceButton {
  text: string;
  variant: 'primary' | 'secondary';
}

interface Service {
  id: string;
  title: string;
  description: string;
  iconBg: string;
  iconSrc: string;
  buttons: ServiceButton[];
}

defineProps<{
  service: Service;
}>();
</script>

<style scoped>
.service-card {
  @apply flex w-[410px] pt-[32px] pr-[32px] pb-[32px] pl-[32px] flex-col gap-[10px] items-start self-stretch shrink-0 flex-nowrap bg-[#fff] rounded-[20px] relative shadow-[0_20px_40px_0_rgba(6,52,45,0.04)];
}

.service-content {
  @apply flex flex-col justify-between items-start self-stretch grow shrink-0 basis-0 flex-nowrap relative;
}

.service-header {
  @apply flex flex-col gap-[24px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.service-icon {
  @apply flex w-[48px] pt-[12px] pr-[12px] pb-[12px] pl-[12px] gap-[10px] items-center shrink-0 flex-nowrap rounded-[100px] relative;
}

.icon-image {
  @apply w-[24px] h-[24px] shrink-0;
}

.service-title {
  @apply h-[29px] shrink-0 basis-auto font-['Object_Sans'] text-[28px] font-bold leading-[28.896px] text-[#000] relative text-left whitespace-nowrap m-0;
}

.service-body {
  @apply flex flex-col gap-[32px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.service-description {
  @apply flex w-[346px] h-[112px] justify-start items-start self-stretch shrink-0 font-['Object_Sans'] text-[18px] font-normal leading-[28px] text-[rgba(0,0,0,0.7)] relative text-left m-0;
}

.service-actions {
  @apply flex gap-[12px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.action-button {
  @apply flex pt-[12px] pr-[24px] pb-[12px] pl-[24px] gap-[10px] justify-center items-center grow shrink-0 basis-0 flex-nowrap rounded-[32px] relative font-['Object_Sans'] font-extrabold border-none cursor-pointer;
}

.action-button--primary {
  @apply h-[48px] bg-[#15695b] text-[#fff] text-[14px] leading-[24px];
}

.action-button--secondary {
  @apply bg-[#e8f0ef] text-[#15695b] text-[14px] leading-[24px];
}
</style>
