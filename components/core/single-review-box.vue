<template>
  <div
    class="review-box w-full p-6 relative z-10 mt-10 flex flex-col gap-2 items-right justify-right bg-light"
  >
    <div class="review-text mt-4 text-right bg-[#F7F7F7] p-2">
      <p class="text-semiDark text-base font-normal leading-relaxed">
        {{ review.comment }}
      </p>
    </div>
    <div class="image-container relative flex items-right justify-right gap-2">
      <img
        :src="review.image"
        class="profile-image w-[56px] h-[56px] object-content rounded-lg mt-4"
        loading="lazy"
        alt="User Avatar"
      />
      <div class="flex flex-col items-right justify-right gap-2">
        <h2 class="text-lg font-semibold text-dark mt-4">
          {{ review.user_name }}
        </h2>
        <p class="text-base text-semiDark font-medium">{{ review.job }}</p>
      </div>
      <img
        src="/img/icons/stars.svg"
        class="profile-image w-[144px] h-[30px] object-content rounded-lg mt-8 mr-4"
        loading="lazy"
        :alt="$t(`app.title`)"
      />
    </div>
  </div>
</template>

<script>
export default {
  props: {
    review: {
      type: Object,
      required: false,
    },
  },
};
</script>

<style lang="scss" scoped>
.review-box {
  position: relative;
  overflow: visible;
  transition: all 0.3s ease-in-out;

  // &::after {
  //   content: "";
  //   position: absolute;
  //   width: 60px;
  //   height: 60px;
  //   background: url(/img/icons/quotes.svg) center / contain no-repeat;
  //   top: 15px;
  //   left: 15px;
  //   z-index: -1;
  //   transition: all 0.3s linear;
  //   animation: rotation 3s linear infinite alternate;
  // }

  &:hover {
    transform: translateY(-10px);
    transition: transform 0.3s ease-in-out;
  }
}

.image-container {
  position: relative;
  z-index: 10;
}
.review-text {
  color: #1e1d1e;
}
</style>
