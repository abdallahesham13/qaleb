<template>
  <section
    class="service w-full pt-[40px] pb-[40px] relative z-10 bg-cover bg-no-repeat bg-[#F7F7F7]"
  >
    <div class="container">
      <div
        class="title flex justify-between content-center items-center mb-5 mt-10"
      >
        <div
          class="heading w-fit flex items-start content-start justify-start flex-col gap-3 mb-5"
        >
          <h2 class="text-primary lg:text-lg text-base font-normal">الخدمات</h2>
          <p class="text-dark lg:text-3xl text-xl font-semibold">
            حلول إنشائية سريعة مستدامة
          </p>
        </div>
        <nuxt-link
          :to="localePath({ path: `/services`, query: { ...$route.query } })"
          class="btn-shape section-btn lg:w-[185px] w-[135px] h-[50px] relative z-10 overflow-hidden flex items-center content-center gap-2 justify-center border-0"
        >
          <span class="text-sm font-bold"> عرض الكل</span>
        </nuxt-link>
      </div>

      <div class="swiper w-full" v-swiper:swiper="options">
        <div class="swiper-wrapper relative pt-10 z-10">
          <div v-for="(service, i) in data" :key="i" class="swiper-slide">
            <serviceBox :service="service" />
          </div>
        </div>

        <div class="swiper-button-prev"></div>
        <div class="swiper-button-next"></div>
        <div class="swiper-pagination"></div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  props: {
    data: {
      type: Array,
      default: {},
    },
  },
  components: {
    serviceBox: () => import(`@/components/core/service-box`),
    heading: () => import(`@/components/core/heading`),
  },
  data() {
    return {
      options: {
        loop: false,
        autoplay: { delay: 3000 },
        keyboard: true,
        pagination: {
          el: ".swiper-pagination",
          clickable: true,
        },
        navigation: {
          nextEl: ".swiper-button-next",
          prevEl: ".swiper-button-prev",
        },
        breakpoints: {
          1024: {
            slidesPerView: 3,
            spaceBetween: 16,
          },
          768: {
            slidesPerView: 2,
            spaceBetween: 16,
          },
          640: {
            slidesPerView: 1,
            spaceBetween: 16,
          },
          320: {
            slidesPerView: 1,
            spaceBetween: 16,
          },
        },
      },
    };
  },
};
</script>

<style lang="scss"></style>
