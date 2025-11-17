<template>
  <div
    class="gallery-box w-full flex flex-col justify-center items-center gap-4 relative z-10 bg-light pb-4"
  >
    <div class="image-contain w-full lg:h-[200px] h-[120px] relative">
      <a
        :href="certificate.image"
        data-fancybox="certificates"
        class="image-contain w-full lg:h-[200px] h-[120px] relative block"
      >
        <img
          :src="certificate.image"
          class="w-full h-full object-cover object-center"
          loading="lazy"
          :alt="$t(`app.title`)"
        />

        <!-- <span class="absolute inset-0 flex items-center justify-center">
          <img
            src="/img/gallery/gallery_icon.svg"
            class="w-[56px] h-[56px] object-contain"
            loading="lazy"
            :alt="$t(`app.title`)"
          />
        </span> -->
      </a>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    certificate: {
      typeof: Object,
      required: false,
    },
  },
  computed: {},
};
</script>

<style lang="scss" scoped>
.gallery-box {
  transition: all 0.3s linear;

  &:hover {
    transform: translateY(-10px);
  }
  .offer-btn {
    width: 100% !important;
  }
  .content {
    button {
      img {
        filter: var(--light-filter);
      }
      border-radius: 8px !important;
      &:hover {
        img {
          filter: var(--primary-filter);
        }
      }
    }
  }
}
</style>
