<template>
  <div class="homepage">
    <div class="hero-wrapper">
      <AppHeader />
      <HeroSection />
    </div>
    <main class="main-content">
      <AboutSection />
      <ServicesSection />
      <PricingSection />
      <ReviewsSection />
      <BlogSection />
      <FAQSection />
      <CTASection />
    </main>
    <AppFooter />
  </div>
</template>

<script setup lang="ts">
import AppHeader from '../components/AppHeader.vue';
import HeroSection from '../components/HeroSection.vue';
import AboutSection from '../components/AboutSection.vue';
import ServicesSection from '../components/ServicesSection.vue';
import PricingSection from '../components/PricingSection.vue';
import ReviewsSection from '../components/ReviewsSection.vue';
import BlogSection from '../components/BlogSection.vue';
import FAQSection from '../components/FAQSection.vue';
import CTASection from '../components/CTASection.vue';
import AppFooter from '../components/AppFooter.vue';
import "./index.css";
</script>

<style scoped>
.homepage {
  @apply main-container flex w-[1440px] flex-col items-start flex-nowrap bg-[#fff] relative overflow-hidden mx-auto my-0;
}

.hero-wrapper {
  @apply flex pt-[12px] pr-[12px] pb-[12px] pl-[12px] flex-col gap-[10px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.main-content {
  @apply w-full flex flex-col;
}
</style>
