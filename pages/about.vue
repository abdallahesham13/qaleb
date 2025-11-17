<template>
  <div>
    <subHeader :title="`من نحن`" />
    <!-- <div class="loading_page section_loading" v-if="loadingPage">
      <div class="loader"></div>
    </div> -->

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
      style="background-image: none !important"
    />
    <home-why
      :data="homeData.goals"
      v-if="homeData?.active_site_models?.goals"
    />
    <home-features />
    <div class="container">
      <div class="titles text-center my-5">
        <div
          class="flex flex-col justify-center items-center content-center text-center gap-4"
        >
          <h2 class="text-primary lg:text-lg text-base font-normal">ما يميزنا</h2>
          <p class="text-dark lg:text-3xl text-xl font-semibold">
            ما نتميز به
          </p>
        </div>
      </div>
      <div
        class="grid lg:grid-cols-2 grid-cols-1 gap-4 mt-10 justify-start items-start place-items-start"
      >
        <div
          v-for="(advantage, i) in advantages"
          :key="i"
          class="box w-full text-start relative z-10 p-3 flex justify-start items-center gap-4 bg-[#F7F7F7]"
        >
          <div
            class="min-w-[56px] h-[56px] rounded-full bg-light flex justify-center items-center"
          >
            <span class="count text-2xl"> {{ advantage.count }}</span>
          </div>
          <span class="number text-semiDark font-bold lg:text-xl text-base">
            {{ advantage.title }}
          </span>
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
    homeAbout: () => import(`@/components/home/home-about`),
    homeFeatures: () => import(`@/components/home/home-features`),
    homeWhy: () => import(`@/components/home/home-why`),
    homeContact: () => import(`@/components/home/home-contact`),
  },

  data() {
    return {
      advantages: [
        {
          count: `1`,
          title: `سرعة التنفيذ للهيكل الخرساني.`,
        },
        {
          count: `2`,
          title: ` جودة سطح الخرسانة بما يُقلّل أعمال التشطيب.`,
        },
        {
          count: `3`,
          title: `إعادة استخدام متكرّرة للقوالب مع احتفاظها بالجودة.`,
        },
        {
          count: `4`,
          title: `وزن خفيف يُسهّل المناولة والنقل داخل الموقع.`,
        },
        {
          count: `5`,
          title: `تكلفة اقتصادية على المدى الطويل `,
        },
        {
          count: `6`,
          title: `حلول معيارية تناسب متطلبات المشروع.`,
        },
        {
          count: `7`,
          title: `صديقة للبيئة: تقليل قطع الأخشاب والمواد الاستهلاكية، والحد من الانبعاثات المرتبطة بالنقل والخدمات اللوجستية.`,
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
    return { title: this.$t(`من نحن`) };
  },
};
</script>
