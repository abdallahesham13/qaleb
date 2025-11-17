<template>
  <div>
    <home-intro :data="homeData.hero_section" />
    <section
      class="w-full pt-[40px] pb-[60px] relative z-10 bg-cover bg-no-repeat bg-[#F7F7F7]"
    >
      <div class="container">
        <div
          class="grid lg:grid-cols-2 grid-cols-1 gap-4 mt-10 justify-center items-center place-items-center"
        >
          <div
            class="our-vision w-full h-[275px] py-10 px-5 flex flex-col justify-center items-center gap-4 bg-light"
          >
            <div class="image-contain w-[56px] h-[56px]">
              <img
                :src="homeData?.visions?.image"
                class="card-img w-full h-full object-contain object-center"
                loading="lazy"
                :alt="$t(`app.title`)"
              />
            </div>
            <h2 class="text-secondary lg:text-2xl text-xl font-bold">
              {{ homeData?.visions?.title }}
            </h2>
            <p
              v-html="homeData?.visions?.description"
              class="text-semiDark lg:text-base text-sm font-normal text-center"
            ></p>
          </div>

          <div
            class="our-message w-full h-[275px] py-10 px-5 flex flex-col justify-center items-center gap-4 bg-light"
          >
            <div class="image-contain w-[56px] h-[56px]">
              <img
                :src="homeData?.messages?.image"
                class="card-img w-full h-full object-cover object-center who-img rounded-[8px]"
                loading="lazy"
                :alt="$t(`app.title`)"
              />
            </div>
            <h2 class="text-secondary lg:text-2xl text-xl font-bold">
              {{ homeData?.messages?.title }}
            </h2>
            <p
              v-html="homeData?.messages?.description"
              class="text-semiDark lg:text-base text-sm font-normal text-center"
            ></p>
          </div>
        </div>
      </div>
    </section>
    <home-about
      :data="homeData.abouts"
      v-if="homeData?.active_site_models?.abouts"
    />

    <home-why
      :data="homeData.goals"
      v-if="homeData?.active_site_models?.goals"
    />

    <home-services
      :data="homeData.services"
      v-if="homeData?.active_site_models?.services"
    />
    <home-projects :data="homeData.products" />

    <HomeFeatures />

    <home-blogs :data="homeData.projects" />

    <home-certificates />

    <home-review
      :data="homeData.testimonials"
      v-if="homeData?.active_site_models?.testimonials"
    />

    <HomeContact />

    <!-- START:: LOADING PAGE -->
    <!-- <div class="loading_page" v-if="loading">
      <div class="loader"></div>
    </div> -->
  </div>
</template>

<script>
import CallToAction from "../components/core/call-to-action.vue";
import HomeContact from "../components/home/home-contact.vue";

export default {
  layout: `home`,
  scrollToTop: true,

  components: {
    homeIntro: () => import(`@/components/home/home-intro`),
    homeAbout: () => import(`@/components/home/home-about`),
    HomeFeatures: () => import(`@/components/home/home-features`),
    homeServices: () => import(`@/components/home/home-services`),
    homeProjects: () => import(`@/components/home/home-projects`),
    homeWhy: () => import(`@/components/home/home-why`),
    homeCertificates: () => import(`@/components/home/home-certificates`),
    homeBlogs: () => import(`@/components/home/home-blogs`),
    homeReview: () => import(`@/components/home/home-review`),
    CallToAction,
    HomeContact,
  },

  data() {
    return {
      options: {
        loop: false,
        autoplay: { delay: 5000 },
        keyboard: true,

        pagination: {
          el: ".swiper-pagination",
          clickable: true,
        },

        breakpoints: {
          1024: {
            slidesPerView: 10,
            spaceBetween: 40,
          },
          768: {
            slidesPerView: 3,
            spaceBetween: 12,
          },
          640: {
            slidesPerView: 3,
            spaceBetween: 12,
          },
          320: {
            slidesPerView: 3,
            spaceBetween: 12,
          },
        },
      },
    };
  },

  computed: {
    homeData() {
      return this.$store.getters["home/getHomeData"];
    },
    // loading() {
    //   return this.$store.getters["home/getIsLoading"];
    // },
  },

  head() {
    return { title: this.$t(`home.title`) };
  },
};
</script>
<style lang="scss">
.loading_page {
  position: fixed;
  background-color: var(--light);
  inset: 0;
  width: 100%;
  height: 100vh;
  z-index: 9999999999;
  display: flex;
  justify-content: center;
  align-items: center;
  &.section_loading {
    position: relative;
    height: 400px;
  }
}
.loader {
  width: 50px;
  aspect-ratio: 1;
  display: grid;
  border: 4px solid #0000;
  border-radius: 50%;
  border-right-color: var(--primary);
  animation: l15 1s infinite linear;
}
.loader::before,
.loader::after {
  content: "";
  grid-area: 1/1;
  margin: 2px;
  border: inherit;
  border-radius: 50%;
  animation: l15 2s infinite;
}
.loader::after {
  margin: 8px;
  animation-duration: 3s;
}
@keyframes l15 {
  100% {
    transform: rotate(1turn);
  }
}
.our-message,
.our-vision {
  transition: all 0.3s linear;
  &:hover {
    transform: translateY(-10px);
  }
}
</style>
