<template>
  <section class="hero-section">
    <div class="hero-content">
      <header class="hero-header">
        <h1 class="hero-title">English: From 0 to Hero</h1>
        <p class="hero-description">
          Whether you're starting from scratch or aiming to perfect your
          skills, I'll guide you every step of the way.
        </p>
      </header>
      <button class="cta-button cta-button--secondary">Book with me</button>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.hero-section {
  @apply h-[624px] self-stretch shrink-0 bg-[rgba(0,0,0,0.13999999999999999)] bg-[url(https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/QMbREdDxGb.png)] bg-cover bg-no-repeat rounded-[32px] relative overflow-hidden z-[1];
}

.hero-content {
  @apply flex w-[631px] flex-col gap-[32px] justify-center items-center flex-nowrap relative z-[2] mt-[164px] mr-0 mb-0 ml-[393px];
}

.hero-header {
  @apply flex w-[631px] flex-col gap-[12px] items-start shrink-0 flex-nowrap relative z-[3];
}

.hero-title {
  @apply flex w-[631px] h-[56px] justify-center items-start shrink-0 basis-auto font-['Object_Sans'] text-[54px] font-bold leading-[55.728px] text-[#fff] tracking-[-1.08px] relative text-center whitespace-nowrap z-[4] m-0;
}

.hero-description {
  @apply flex w-[631px] h-[60px] justify-center items-start shrink-0 font-['Object_Sans'] text-[20px] font-normal leading-[30px] text-[rgba(255,255,255,0.7)] relative text-center z-[5] m-0;
}

.cta-button {
  @apply flex pt-[16px] pr-[32px] pb-[16px] pl-[32px] gap-[10px] justify-center items-center shrink-0 flex-nowrap rounded-[32px] relative font-['Object_Sans'] font-extrabold border-none cursor-pointer;
}

.cta-button--secondary {
  @apply w-[174px] bg-[#fff] text-[#000] text-[16px] leading-[24px];
}
</style>
