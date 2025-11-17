<template>
  <div>
    <subHeader :title="`معرض الصور`" />
    <!-- START:: LOADING PAGE -->
    <div class="loading_page section_loading" v-if="loadingPage">
      <div class="loader"></div>
    </div>
    <div class="course-main w-full lg:pt-[80px] pt-10 z-10 relative" v-else>
      <div class="container">
        <div
          class="courses w-full relative z-10 pb-5 grid lg:grid-cols-3 grid-cols-1 gap-5"
        >
          <div v-for="(blog, i) in projects" :key="i">
            <blogBox :blog="blog" />
          </div>
        </div>
      </div>
    </div>

    <CorePagination
      :pagination="meta"
      @page-changed="updatePage"
      v-if="projects.length > 0"
    />
    <home-contact />
  </div>
</template>

<script>
export default {
  layout: "home",
  scrollToTop: true,
  data() {
    return {
      projects: [],
      loadingPage: false,
      meta: {
        current_page: 1,
        per_page: null,
        total: 0,
      },
    };
  },
  components: {
    CorePagination: () => import("@/components/core/Pagination.vue"),
    subHeader: () => import(`@/components/core/subHeader`),
    homeContact: () => import(`@/components/home/home-contact`),
    blogBox: () => import("@/components/core/blog-box.vue"),
  },
  async mounted() {
    const page = parseInt(this.$route.query.page || 1);
    await this.fetchData(page);
  },

  methods: {
    async fetchData(page) {
      this.loadingPage = true;
      try {
        const response = await this.$axios.get("site/projects", {
          params: { page },
        });
        const { data, meta } = response.data;
        this.projects = data;
        this.meta = meta;
      } catch (error) {
        console.error("Failed to fetch data:", error);
      } finally {
        this.loadingPage = false;
      }
    },

    async updatePage(page) {
      await this.fetchData(page);
    },
  },
  head() {
    return { title: this.$t(`معرض الصور`) };
  },
};
</script>
