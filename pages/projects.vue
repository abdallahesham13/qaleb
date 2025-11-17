<template>
  <div>
    <subHeader :title="`أعمالنا`" />

    <div class="course-main w-full lg:pt-[80px] pt-10 pb-10 z-10 relative">
      <div class="container">
        <div
          class="courses w-full relative z-10 pb-5 grid lg:grid-cols-3 grid-cols-1 gap-5"
        >
          <div v-for="(project, i) in homeData.projects" :key="i" class="swiper-slide">
            <projectBox :project="project" />
          </div>
        </div>
      </div>
    </div>
    <home-contact />
  </div>
</template>

<script>
export default {
  layout: `home`,
  scrollToTop: true,

  components: {
    subHeader: () => import(`@/components/core/subHeader`),
    projectBox: () => import(`@/components/core/project-box`),
    homeContact: () => import(`@/components/home/home-contact`),
  },

  data() {
    return {
    };
  },

  computed: {
    homeData() {
      return this.$store.getters["home/getHomeData"];
    },
  },

  head() {
    return { title: this.$t(`أعمالنا`) };
  },
};
</script>
