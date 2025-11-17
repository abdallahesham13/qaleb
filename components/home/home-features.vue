<template>
  <section
    class="features w-full pt-[40px] pb-[40px] relative z-10 bg-cover bg-no-repeat bg-[#F7F7F7]"
  >
    <div class="container">
      <div class="titles text-center mb-5">
        <div
          class="flex flex-col justify-center items-center content-center text-center gap-4"
        >
          <h2 class="text-primary lg:text-lg text-base font-normal">قيمنا</h2>
          <p class="text-dark lg:text-3xl text-xl font-semibold">
            كفاءة إنشائية بجودة مستدامة
          </p>
        </div>
      </div>

      <div
        class="grid lg:grid-cols-4 grid-cols-2 gap-4 mt-10 justify-center items-center place-items-center"
      >
        <div
          v-for="(feature, i) in features"
          :key="i"
          class="box w-full text-center relative z-10"
        >
          <div
            class="image-contain w-[80px] h-[80px] flex justify-center items-center content-center relative text-center rounded-full mx-auto mb-[12px]"
          >
            <img
              :src="feature.img"
              class="w-full h-full object-contain object-center"
              :alt="$t(`app.title`)"
            />
          </div>
          <p class="number text-secondary font-bold lg:text-xl text-base mb-4">
            {{ feature.title }}
          </p>

          <span class="text-semiDark lg:text-lg text-sm font-normal">
            {{ feature.desc }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  data() {
    return {
      features: [
        {
          title: `الجودة الهندسية`,
          img: `img/features/icons_1.svg`,
        },
        {
          title: ` المعيارية والإنضباط`,
          img: `img/features/icons_2.svg`,
        },
        {
          title: `السلامة`,
          img: `img/features/icons_3.svg`,
        },
        {
          title: `الشراكة والمسؤولية`,
          img: `img/features/icons_7.svg`,
        },
        {
          title: `الاستدامة`,
          img: `img/features/icons_4.svg`,
        },
        {
          title: `الكفاءة وتقليل الهدر`,
          img: `img/features/icons_5.svg`,
        },
        {
          title: `التطوير المستمر`,
          img: `img/features/icons_6.svg`,
        },
      ],
    };
  },
};
</script>

<style lang="scss">
.features {
  position: relative;
  .box {
    transition: all 0.3s linear;
    overflow: hidden;
    background-color: var(--light);
    cursor: pointer;
    .image-contain {
      img {
        animation: fadeInLeft 0.4s linear;
        filter: var(--primary-filter);
      }
    }
    &::after {
      content: "";
      position: absolute;
      width: 100%;
      height: 0px;
      background-color: var(--primary);
      bottom: 0;
      left: 0;
      z-index: -1;
      transition: all 0.3s linear;
    }

    &:hover {
      transform: translateY(-10px);

      &::after {
        height: 100%;
      }

      .image-contain {
        img {
          animation: fadeInLeft 0.4s linear;
          filter: var(--dark-filter);
        }

        &::after {
          height: 100%;
        }
      }

      p {
        color: var(--light);
      }
    }
  }
}
</style>
