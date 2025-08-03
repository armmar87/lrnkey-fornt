<template>
  <section class="about-section">
    <div class="about-container">
      <figure class="about-image">
        <img src="https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/7zD5HC9yXD.png" alt="English teacher" class="teacher-image" />
      </figure>
      <article class="about-content">
        <header class="about-header">
          <h2 class="section-title">Why you should choose me</h2>
        </header>
        <div class="features-list">
          <div class="feature-item">
            <div class="feature-icon">
              <img src="https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/8rnjopxSvP.png" alt="Personalized learning icon" class="icon-image" />
            </div>
            <p class="feature-description">
              Personalized Learning: I adapt my teaching methods to suit
              your specific needs and goals for optimal results.
            </p>
          </div>
          <div class="feature-item">
            <div class="feature-icon">
              <img src="https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/tOysjoJxxs.png" alt="Proven expertise icon" class="icon-image" />
            </div>
            <p class="feature-description">
              Proven Expertise: I highlight your strengths to help you
              succeed in exams, certifications, or job opportunities.
            </p>
          </div>
          <div class="feature-item">
            <div class="feature-icon">
              <img src="https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/DMdmp76nFs.png" alt="Flexible approach icon" class="icon-image" />
            </div>
            <p class="feature-description">
              Flexible Approach: My lessons are tailored to make learning
              enjoyable and effective.
            </p>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.about-section {
  @apply flex w-[1440px] pt-[80px] pr-[80px] pb-[80px] pl-[80px] flex-col gap-[10px] items-start shrink-0 flex-nowrap bg-[#f3f7f7] relative overflow-hidden z-30;
}

.about-container {
  @apply flex gap-[40px] items-center self-stretch shrink-0 flex-nowrap relative z-[31];
}

.about-image {
  @apply w-[650px] h-[482px] shrink-0 rounded-[16px] relative overflow-hidden z-[32] m-0;
}

.teacher-image {
  @apply w-full h-full object-cover;
}

.about-content {
  @apply flex w-[590px] pt-[20px] pr-0 pb-[20px] pl-0 flex-col justify-between items-start self-stretch shrink-0 flex-nowrap relative z-[33];
}

.about-header {
  @apply flex w-[486px] flex-col gap-[12px] items-start shrink-0 flex-nowrap relative z-[34];
}

.section-title {
  @apply flex w-[486px] h-[104px] justify-start items-start shrink-0 font-['Object_Sans'] text-[44px] font-bold leading-[52px] text-[#000] tracking-[-0.88px] relative text-left z-[35] m-0;
}

.features-list {
  @apply flex flex-col gap-[32px] items-start self-stretch shrink-0 flex-nowrap relative z-[36];
}

.feature-item {
  @apply flex gap-[4px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.feature-icon {
  @apply flex w-[24px] h-[24px] gap-[10px] justify-center items-center shrink-0 flex-nowrap relative;
}

.icon-image {
  @apply w-[9.5px] h-[9.854px] shrink-0;
}

.feature-description {
  @apply flex w-[530px] h-[52px] justify-start items-start grow shrink-0 basis-0 font-['Object_Sans'] text-[18px] font-normal leading-[26px] text-[rgba(0,0,0,0.7)] relative text-left m-0;
}
</style>
