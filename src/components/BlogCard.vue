<template>
  <article class="blog-card">
    <figure class="blog-image">
      <img :src="post.imageUrl" :alt="post.title" class="post-image" />
    </figure>
    <div class="blog-content">
      <time :datetime="formatDate(post.date)" class="post-date">{{ post.date }}</time>
      <header class="blog-header">
        <h3 class="post-title">{{ post.title }}</h3>
        <p class="post-excerpt">{{ post.excerpt }}</p>
      </header>
    </div>
  </article>
</template>

<script setup lang="ts">
interface BlogPost {
  id: string;
  title: string;
  excerpt: string;
  date: string;
  imageUrl: string;
}

defineProps<{
  post: BlogPost;
}>();

const formatDate = (dateString: string): string => {
  return new Date(dateString).toISOString().split('T')[0];
};
</script>

<style scoped>
.blog-card {
  @apply flex w-[410px] pt-[12px] pr-[12px] pb-[12px] pl-[12px] flex-col gap-[10px] items-start self-stretch shrink-0 flex-nowrap bg-[#fff] rounded-[20px] relative shadow-[0_20px_40px_0_rgba(6,52,45,0.04)];
}

.blog-image {
  @apply flex w-[386px] h-[217px] pt-[10px] pr-[10px] pb-[10px] pl-[10px] items-start shrink-0 flex-nowrap rounded-[16px] relative overflow-hidden m-0;
}

.post-image {
  @apply w-full h-full object-cover;
}

.blog-content {
  @apply flex w-[386px] pt-[12px] pr-[12px] pb-[12px] pl-[12px] flex-col gap-[16px] items-start shrink-0 flex-nowrap relative;
}

.post-date {
  @apply flex w-[344px] h-[20px] justify-start items-start shrink-0 basis-auto font-['Object_Sans'] text-[14px] font-normal opacity-50 leading-[20px] text-[#000] relative text-left whitespace-nowrap;
}

.blog-header {
  @apply flex flex-col gap-[12px] items-start self-stretch shrink-0 flex-nowrap relative;
}

.post-title {
  @apply self-stretch shrink-0 basis-auto font-['Object_Sans'] text-[24px] font-bold leading-[30px] text-[#000] tracking-[-0.72px] relative text-left m-0;
}

.post-excerpt {
  @apply flex justify-start items-start self-stretch shrink-0 font-['Object_Sans'] text-[16px] font-normal opacity-60 leading-[24px] text-[#000] relative text-left overflow-hidden m-0;
}
</style>
