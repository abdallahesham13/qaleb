<template>
  <section class="certificate w-full pt-[40px] pb-[40px] relative z-10">
    <div class="container">
      <div class="title flex justify-between items-center">
        <div
          class="heading w-fit flex items-start content-start justify-start flex-col gap-3 mb-5"
        >
          <h2 class="text-primary lg:text-lg text-base font-normal">
            الاعتمادات والشهادات
          </h2>
          <p class="text-dark lg:text-3xl text-xl font-semibold">
            شهاداتنا التي نفخر بها
          </p>
        </div>
        <nuxt-link
          :to="
            localePath({ path: `/certificates`, query: { ...$route.query } })
          "
          class="btn-shape section-btn lg:w-[185px] w-[135px] h-[50px] relative z-10 overflow-hidden flex items-center content-center gap-2 justify-center border-0"
        >
          <span class="text-sm font-bold"> عرض الكل</span>
        </nuxt-link>
      </div>

      <div class="swiper w-full" v-swiper:swiper="options">
        <div class="swiper-wrapper relative pt-10 z-10">
          <div
            v-for="(certificate, i) in certificates"
            :key="i"
            class="swiper-slide"
          >
            <certificateBox :certificate="certificate" />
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
  components: {
    certificateBox: () => import(`@/components/core/certificate-box`),
    heading: () => import(`@/components/core/heading`),
  },
  // props: {
  //   data: {
  //     type: Array,
  //     default: {},
  //   },
  // },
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
          1024: { slidesPerView: 4, spaceBetween: 16 },
          768: { slidesPerView: 2, spaceBetween: 16 },
          640: { slidesPerView: 1, spaceBetween: 16 },
          320: { slidesPerView: 1, spaceBetween: 16 },
        },
      },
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
};
</script>

<style lang="scss"></style>
