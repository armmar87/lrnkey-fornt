<template>
  <footer class="site-footer">
    <div class="footer-content">
      <section class="footer-main">
        <div class="footer-info">
          <header class="footer-header">
            <h2 class="footer-title">Refer Friends & Earn Lrnkoins</h2>
          </header>
          <p class="footer-description">
            Empowers you to create unforgettable learning experiences that
            unleash potential
          </p>
        </div>
        <nav class="footer-navigation">
          <ul class="footer-nav-list">
            <li class="footer-nav-item">
              <a href="#" class="footer-nav-link">About me</a>
            </li>
            <li class="footer-nav-item">
              <a href="#" class="footer-nav-link">Resources</a>
            </li>
            <li class="footer-nav-item">
              <a href="#" class="footer-nav-link">Book with me</a>
            </li>
            <li class="footer-nav-item">
              <a href="#" class="footer-nav-link">Blog</a>
            </li>
            <li class="footer-nav-item">
              <a href="#" class="footer-nav-link">FAQ</a>
            </li>
          </ul>
        </nav>
      </section>
      <div class="referral-section">
        <div class="referral-link">
          <span class="referral-url">https://lrnke.com?ref_token=Liksl</span>
          <button class="copy-button">Copy Link</button>
        </div>
      </div>
    </div>
    <div class="footer-bottom">
      <div class="footer-legal">
        <span class="copyright">2024 All rights reserved</span>
        <nav class="legal-links">
          <a href="#" class="legal-link">Security</a>
          <a href="#" class="legal-link">Privacy Policy</a>
        </nav>
      </div>
      <div class="social-links">
        <a href="#" class="social-link" aria-label="Facebook">
          <img src="https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/nTeyMyKFcy.png" alt="Facebook" class="social-icon" />
        </a>
        <a href="#" class="social-link" aria-label="Twitter">
          <img src="https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/c4mXP13JUR.png" alt="Twitter" class="social-icon" />
        </a>
        <a href="#" class="social-link" aria-label="LinkedIn">
          <img src="https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/43zHgG2gOd.png" alt="LinkedIn" class="social-icon" />
        </a>
        <a href="#" class="social-link" aria-label="Instagram">
          <img src="https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/F9D6TGME1B.png" alt="Instagram" class="social-icon" />
        </a>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
</script>

<style scoped>
.site-footer {
  @apply flex w-[1440px] flex-col items-start shrink-0 flex-nowrap bg-[#fff] relative;
}

.footer-content {
  @apply flex pt-[60px] pr-[80px] pb-[60px] pl-[80px] flex-col gap-[60px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.footer-main {
  @apply flex flex-col gap-[24px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.footer-info {
  @apply flex justify-between items-start self-stretch shrink-0 flex-nowrap relative;
}

.footer-header {
  @apply flex w-[489px] flex-col gap-[20px] items-start shrink-0 flex-nowrap relative;
}

.footer-title {
  @apply h-[33px] shrink-0 basis-auto font-['Object_Sans'] text-[32px] font-bold leading-[33px] text-[#000] tracking-[-0.64px] relative text-left whitespace-nowrap m-0;
}

.footer-description {
  @apply flex w-[489px] h-[48px] justify-start items-start self-stretch shrink-0 font-['Object_Sans'] text-[16px] font-normal leading-[24px] text-[#000] tracking-[-0.32px] relative text-left m-0;
}

.footer-navigation {
  @apply flex w-[506px] gap-[48px] items-center shrink-0 flex-nowrap relative;
}

.footer-nav-list {
  @apply flex w-[506px] gap-[4px] items-start shrink-0 flex-nowrap relative list-none m-0 p-0;
}

.footer-nav-item {
  @apply flex pt-[12px] pr-[16px] pb-[12px] pl-[16px] justify-center items-center shrink-0 flex-nowrap relative;
}

.footer-nav-link {
  @apply h-[24px] shrink-0 basis-auto font-['Object_Sans'] text-[16px] font-normal leading-[24px] text-[#000] tracking-[-0.32px] relative text-left whitespace-nowrap no-underline;
}

.referral-section {
  @apply w-full;
}

.referral-link {
  @apply flex w-[427px] pt-[8px] pr-[8px] pb-[8px] pl-[24px] justify-between items-center shrink-0 flex-nowrap bg-[#f3f7f7] rounded-[100px] relative;
}

.referral-url {
  @apply flex w-[255px] h-[24px] justify-center items-start shrink-0 basis-auto font-['Object_Sans'] text-[16px] font-normal leading-[24px] text-[rgba(0,0,0,0.4)] relative text-center whitespace-nowrap;
}

.copy-button {
  @apply flex w-[122px] h-[48px] pt-[12px] pr-[24px] pb-[12px] pl-[24px] gap-[10px] justify-center items-center shrink-0 flex-nowrap bg-[#15695b] rounded-[32px] relative font-['Object_Sans'] text-[14px] font-extrabold leading-[24px] text-[#fff] border-none cursor-pointer;
}

.footer-bottom {
  @apply flex justify-between items-center self-stretch shrink-0 flex-nowrap relative;
}

.footer-legal {
  @apply flex w-[389px] gap-[48px] items-center shrink-0 flex-nowrap relative;
}

.copyright {
  @apply flex w-[165px] h-[22px] justify-center items-start shrink-0 basis-auto font-['Object_Sans'] text-[14px] font-normal leading-[22px] text-[#000] relative text-center whitespace-nowrap;
}

.legal-links {
  @apply flex w-[176px] gap-[24px] items-center shrink-0 flex-nowrap relative;
}

.legal-link {
  @apply flex pt-[4px] pr-0 pb-[4px] pl-0 gap-[4px] justify-center items-center shrink-0 flex-nowrap relative font-['Object_Sans'] text-[14px] font-normal leading-[22px] text-[#000] no-underline;
}

.social-links {
  @apply flex w-[176px] gap-[16px] items-center shrink-0 flex-nowrap relative;
}

.social-link {
  @apply flex w-[32px] pt-[8px] pr-[8px] pb-[8px] pl-[8px] gap-[8px] items-start shrink-0 flex-nowrap bg-[rgba(0,0,0,0.05)] rounded-[100px] relative no-underline;
}

.social-icon {
  @apply w-[16px] h-[16px] shrink-0;
}
</style>
