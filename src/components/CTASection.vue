<template>
  <section class="cta-section">
    <div class="cta-background">
      <div class="cta-content">
        <header class="cta-header">
          <h2 class="cta-title">Book your first session today and unlock your potential.</h2>
          <p class="cta-description">
            Ready to take the next step in mastering English?<br />
            Reach out to book your session or get your questions answered.
          </p>
        </header>
        <button class="cta-button">Book Now</button>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.cta-section {
  @apply flex w-[1440px] pt-[12px] pr-[12px] pb-[12px] pl-[12px] flex-col gap-[10px] items-start shrink-0 flex-nowrap bg-[#f3f7f7] relative;
}

.cta-background {
  @apply w-[1416px] h-[413px] shrink-0 rounded-[32px] relative overflow-hidden bg-gradient-to-r from-[#15695b] to-[#0d4a3f];
}

.cta-content {
  @apply flex w-[664px] h-[252px] flex-col gap-[32px] justify-center items-center flex-nowrap absolute top-[82px] left-[376px];
}

.cta-header {
  @apply flex w-[664px] flex-col gap-[12px] items-center shrink-0 flex-nowrap relative;
}

.cta-title {
  @apply flex w-[598px] h-[96px] justify-center items-start shrink-0 font-['Object_Sans'] text-[40px] font-bold leading-[48px] text-[#fff] tracking-[-0.8px] relative text-center m-0;
}

.cta-description {
  @apply flex w-[664px] h-[56px] justify-center items-start shrink-0 font-['Object_Sans'] text-[20px] font-normal leading-[28px] text-[rgba(255,255,255,0.7)] relative text-center overflow-hidden m-0;
}

.cta-button {
  @apply flex w-[147px] pt-[16px] pr-[32px] pb-[16px] pl-[32px] gap-[10px] justify-center items-center shrink-0 flex-nowrap bg-[#fff] rounded-[32px] relative font-['Object_Sans'] text-[16px] font-extrabold leading-[24px] text-[#000] border-none cursor-pointer;
}
</style>
