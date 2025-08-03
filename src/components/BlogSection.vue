<template>
  <section class="blog-section">
    <div class="blog-container">
      <header class="blog-header">
        <h2 class="section-title">Recent blog posts</h2>
      </header>
      <div class="blog-grid">
        <BlogCard
          v-for="post in blogPosts"
          :key="post.id"
          :post="post"
        />
      </div>
      <button class="view-more-button">View more</button>
    </div>
  </section>
</template>

<script setup lang="ts">
import BlogCard from './BlogCard.vue';

interface BlogPost {
  id: string;
  title: string;
  excerpt: string;
  date: string;
  imageUrl: string;
}

const blogPosts: BlogPost[] = [
  {
    id: 'post-1',
    title: 'English for dummies',
    excerpt: 'A step-by-step beginner\'s guide to learning English the fun way.',
    date: 'October 21, 2020',
    imageUrl: 'https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/ufFk5vFw7o.png'
  },
  {
    id: 'post-2',
    title: 'Effective Study Techniques for Students',
    excerpt: 'Maximize your learning potential with these proven strategies.',
    date: 'October 21, 2020',
    imageUrl: 'https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/3cbgSDepNQ.png'
  },
  {
    id: 'post-3',
    title: 'How to tell your English level',
    excerpt: 'Understand where you stand and plan your path to fluency.',
    date: 'October 21, 2020',
    imageUrl: 'https://codia-f2c.s3.us-west-1.amazonaws.com/image/2025-07-20/XjttL8VR5J.png'
  }
];
</script>

<style scoped>
.blog-section {
  @apply flex w-[1440px] pt-[80px] pr-[80px] pb-[80px] pl-[80px] flex-col gap-[60px] items-center shrink-0 flex-nowrap bg-[#fff] rounded-tl-[48px] rounded-tr-[48px] rounded-br-none rounded-bl-none relative overflow-hidden;
}

.blog-container {
  @apply w-full flex flex-col gap-[60px] items-center;
}

.blog-header {
  @apply w-full text-center;
}

.section-title {
  @apply h-[52px] self-stretch shrink-0 basis-auto font-['Object_Sans'] text-[44px] font-bold leading-[52px] text-[#000] tracking-[-0.88px] relative text-center whitespace-nowrap m-0;
}

.blog-grid {
  @apply flex gap-[24px] items-center self-stretch shrink-0 flex-nowrap relative;
}

.view-more-button {
  @apply flex w-[135px] h-[48px] pt-[12px] pr-[24px] pb-[12px] pl-[24px] gap-[10px] justify-center items-center shrink-0 flex-nowrap bg-[#15695b] rounded-[32px] relative font-['Object_Sans'] text-[16px] font-extrabold leading-[24px] text-[#fff] border-none cursor-pointer;
}
</style>
