<template>
  <section class="about-us w-full relative z-10 bg-cover bg-no-repeat">
    <div class="container">
      <div
        class="grid lg:grid-cols-[1fr,1fr] grid-cols-1 lg:gap-20 gap-10 lg:pt-20 lg:pb-20 pb-10 pt-10"
      >
        <div
          class="download-contain w-full h-full flex flex-col justify-center overflow-hidden lg:order-1 order-2"
        >
          <p
            class="small-title text-primary lg:text-lg text-base font-normal mb-5"
          >
            عن شركة قالب
          </p>
          <h2 class="text-dark lg:text-3xl text-2xl font-bold mb-3">
            {{ data.title }}
          </h2>

          <p
            class="text-semiDark lg:text-lg text-base font-normal mb-10"
            v-html="highlight(data.description, $t('app.title'))"
          ></p>

          <nuxt-link
            :to="
              localePath({ path: `/reservation`, query: { ...$route.query } })
            "
            class="btn-shape primary-btn w-[185px] h-[50px] relative z-10 overflow-hidden flex items-center content-center gap-2 justify-center border"
          >
            <span class="text-sm font-bold"> طلب استشارة</span>
          </nuxt-link>
        </div>
        <div
          class="image-contain w-full h-full flex flex-col justify-center overflow-hidden lg:order-2 order-1"
        >
          <img
            :src="data.image"
            class="card-img w-full h-full object-cover object-center who-img"
            loading="lazy"
            :alt="$t(`app.title`)"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import Titles from "../core/heading.vue";
export default {
  props: {
    data: {
      type: Object,
    },
  },
  data() {
    return {};
  },
  computed: {
    homeData() {
      return this.$store.getters["home/getHomeData"];
    },
  },

  methods: {
    highlight(description, word) {
      const regex = new RegExp(`(${word})`, "g");
      return (
        description &&
        description.replace(
          regex,
          `<span class='text-primary lg:text-2xl text-lg font-bold'>$1</span>`
        )
      );
    },
  },

  components: {
    Titles,
    CallToAction: () => import(`@/components/core/call-to-action`),
  },
  name: "CardList",
};
</script>

<style lang="scss">
.about-us {
  position: relative;

  .download-contain {
    .name-line {
      animation: clipLeft 5s linear infinite alternate;
    }
  }
  .image-contain {
    animation: translateY 1s linear infinite alternate;
  }
}
</style>
