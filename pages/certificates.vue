<template>
  <div>
    <subHeader :title="`شهاداتنا`" />

    <div class="course-main w-full lg:pt-[80px] pt-10 pb-10 z-10 relative">
      <div class="container">
        <div
          class="courses w-full relative z-10 pb-5 grid lg:grid-cols-4 grid-cols-2 gap-5"
        >
          <div v-for="(certificate, i) in certificates" :key="i">
            <certificateBox :certificate="certificate" />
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
    certificateBox: () => import(`@/components/core/certificate-box`),
    homeContact: () => import(`@/components/home/home-contact`),
  },

  data() {
    return {
      certificates: [
        {
          image: `/img/certificates/certificate.png`,
        },
        {
          image: `/img/certificates/certificate.png`,
        },
        {
          image: `/img/certificates/certificate.png`,
        },
        {
          image: `/img/certificates/certificate.png`,
        },
      ],
    };
  },

  computed: {
    homeData() {
      return this.$store.getters["home/getHomeData"];
    },
  },

  head() {
    return { title: this.$t(`شهاداتنا`) };
  },
};
</script>
