<template>
  <div
    class="service-box w-full relative z-10 flex flex-col justify-center items-center content-center gap-3 pb-4 bg-light"
  >
    <div
      class="image-contain lg:min-w-[50%] w-full lg:min-h-[244px] min-h-[200px] h-[200px] rounded-[4px] flex justify-center items-center content-center"
    >
      <img
        class="w-full h-full min-h-full object-cover object-center"
        :src="service.image"
        loading="lazy"
        :alt="$t(`app.title`)"
      />
    </div>

    <div
      class="service-contain flex flex-col justify-center items-center content-center gap-4 mt-4 w-full"
    >
      <img
        class="w-[56px] h-[56px] object-contain object-center"
        src="/img/services/service-img.svg"
        loading="lazy"
        :alt="$t(`app.title`)"
      />
      <h2 class="text-secondary lg:text-lg text-base font-bold z-10 relative mt-3">
        {{ service.name }}
      </h2>
      <!-- <p
        class="text-semiDark font-normal lg:text-base text-sm z-10 relative"
      >
        {{ service.description }}
      </p> -->

      <button
        class="btn-shape primary-btn w-[90%] h-[44px] relative z-10 overflow-hidden flex items-center content-center gap-2 justify-center text-center mt-4 border"
        @click.prevent="
          $router.push(
            localePath({
              path: `/reservation`,
              query: { ...$route.query },
            })
          )
        "
      >
        <span class="text-sm font-bold text-primary"> طلب الخدمة</span>
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    service: {
      type: Object,
      required: false,
    },
  },
};
</script>

<style lang="scss" scoped>
.service-box {
  transition: all 0.3s linear;
  position: relative;
  &:hover {
    transform: translateY(-10px);
  }
  .service-contain{
    img{
      position: absolute;
      top: 53%;
      left: 43%;
    }
  }
}
</style>
