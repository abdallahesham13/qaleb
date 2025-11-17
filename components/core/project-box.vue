<template>
  <div
    class="gallery-box w-full lg:h-[405px] h-[300px] flex flex-col justify-end items-center gap-4 relative z-10 bg-cover bg-no-repeat bg-[#FAF0ED] p-6"
    :style="`background-image: url(${project.image})`"
  >
    <h3 class="text-light lg:text-lg font-bold">{{ project.title }}</h3>

    <p
      v-html="highlight(project.description, $t('app.title'))"
      class="text-light lg:text-base text-sm font-normal text-center"
    ></p>
  </div>
</template>

<script>
export default {
  props: {
    project: {
      typeof: Object,
      required: false,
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
};
</script>

<style lang="scss" scoped>
.gallery-box {
  transition: all 0.3s linear;
  &:hover {
    // transform: translateY(-10px);
    transform: scale(1.1);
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
