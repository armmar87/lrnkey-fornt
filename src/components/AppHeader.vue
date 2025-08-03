<template>
  <header class="site-header">
    <nav class="main-navigation">
      <ul class="nav-menu">
        <li class="nav-item nav-item--active">
          <a href="#" class="nav-link">Homepage</a>
        </li>
        <li class="nav-item">
          <a href="#" class="nav-link">About me</a>
        </li>
        <li class="nav-item">
          <a href="#" class="nav-link">Resources</a>
        </li>
        <li class="nav-item">
          <a href="#" class="nav-link">My schedule</a>
        </li>
        <li class="nav-item">
          <a href="#" class="nav-link">Blog</a>
        </li>
        <li class="nav-item">
          <a href="#" class="nav-link">FAQ</a>
        </li>
      </ul>
      <button class="cta-button cta-button--primary">Book with me</button>
    </nav>
    <div class="notification-badge">
      <span class="notification-count">2</span>
      <div class="user-avatar">
        <img src="https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/jjqMCMfX4E.png" alt="User avatar" class="avatar-image" />
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
</script>

<style scoped>
.site-header {
  @apply flex w-[886px] gap-[12px] items-center flex-nowrap relative z-[8] mt-[20px] mr-0 mb-0 ml-[265px];
}

.main-navigation {
  @apply flex w-[818px] pt-[4px] pr-[4px] pb-[4px] pl-[16px] gap-[24px] items-center shrink-0 flex-nowrap bg-[#fff] rounded-[100px] border-solid border border-[rgba(0,0,0,0.1)] relative overflow-hidden shadow-[0_20px_40px_0_rgba(6,52,45,0.04)] z-[9];
}

.nav-menu {
  @apply flex w-[630px] gap-[12px] items-center shrink-0 flex-nowrap relative z-10 list-none m-0 p-0;
}

.nav-item {
  @apply flex pt-[10px] pr-[12px] pb-[10px] pl-[12px] justify-center items-center shrink-0 flex-nowrap relative;
}

.nav-item--active .nav-link {
  @apply text-[#000];
}

.nav-link {
  @apply h-[24px] shrink-0 basis-auto font-['Object_Sans'] text-[16px] font-bold leading-[24px] text-[rgba(0,0,0,0.5)] relative text-left whitespace-nowrap no-underline;
}

.cta-button {
  @apply flex pt-[12px] pr-[24px] pb-[12px] pl-[24px] gap-[10px] justify-center items-center shrink-0 flex-nowrap rounded-[32px] relative font-['Object_Sans'] font-extrabold border-none cursor-pointer;
}

.cta-button--primary {
  @apply w-[144px] h-[48px] bg-[#15695b] text-[#fff] text-[14px] leading-[24px];
}

.notification-badge {
  @apply w-[56px] h-[56px] shrink-0 relative z-[25];
}

.notification-count {
  @apply flex w-[24px] pt-[5px] pr-0 pb-[5px] pl-0 flex-col gap-[10px] justify-center items-center flex-nowrap bg-[#f14e51] rounded-[100px] relative z-[28] mt-[-3px] mr-0 mb-0 ml-[35px] h-[14px] self-stretch shrink-0 basis-auto font-['Object_Sans'] text-[14px] font-bold leading-[14px] text-[#fff] text-center whitespace-nowrap;
}

.user-avatar {
  @apply w-[56px] h-[56px] bg-[#fff] rounded-[100px] border-solid border border-[rgba(0,0,0,0.1)] absolute top-0 left-0 overflow-hidden z-[26];
}

.avatar-image {
  @apply w-[32px] h-[32px] relative z-[27] mt-[12px] mr-0 mb-0 ml-[12px];
}
</style>
