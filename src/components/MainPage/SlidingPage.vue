<template>
  <div class="">
    <q-carousel
      arrows
      animated
      infinite
      :autoplay="autoplay"
      v-model="slide"
      height="85vh"
    >
      <q-carousel-slide
        v-for="slides in slideImg"
        :key="slides.id"
        v-bind="slides"
        :name="slides.id"
        :img-src="slides.image"
      >
      </q-carousel-slide>
    </q-carousel>
  </div>
</template>

<script>
import { ref } from "vue";

export default {
  setup() {
    const slide = ref(0);
    const slideImg = ref([
      {
        id: 0,
        image:
          "https://scontent-hkt1-1.xx.fbcdn.net/v/t1.15752-9/294873636_362301092570271_7316956494633010358_n.jpg?_nc_cat=102&ccb=1-7&_nc_sid=ae9488&_nc_eui2=AeH8zXHMKfaXHExeC1nEOxW9-pcFtgnFGrD6lwW2CcUasOFffez-SDF-f2B_CO7oaNyOyDlCS1du5qlgtVBJSXLC&_nc_ohc=g0SQ3OUEsegAX8PH8W-&_nc_ht=scontent-hkt1-1.xx&oh=03_AVJ7tl85EF4zb3YRBpRSKNOkC1sAx22K-CA33jPx4NfByg&oe=6308F157",
      },
      {
        id: 1,
        image:
          "https://scontent-hkt1-2.xx.fbcdn.net/v/t1.15752-9/291687569_429646265774243_1159485014289001792_n.jpg?_nc_cat=104&ccb=1-7&_nc_sid=ae9488&_nc_eui2=AeF1iMk_16rh57ApqGYEsG5GNamQegJ0IjE1qZB6AnQiMbohpcM-vsB5ZuhZ6rOjztOaYgR4ATVHqX-YcwxDVwxV&_nc_ohc=aAU0Qnx2um8AX8KYrAm&_nc_ht=scontent-hkt1-2.xx&oh=03_AVJUG82euLGeV9pr4RUBLZM4V429CRvYS-qXKDTlcV0nOQ&oe=6307E14C",
      },
      {
        id: 2,
        image:
          "https://scontent-hkt1-2.xx.fbcdn.net/v/t1.15752-9/292587400_411916927416093_1474577273658210162_n.jpg?_nc_cat=107&ccb=1-7&_nc_sid=ae9488&_nc_eui2=AeFCh6ZW5DjxcxSNeasjt-mbtzx6cmisW3m3PHpyaKxbec0fSj1UMOR8dTWqMSjIb1Ix1b3vFONwTzraxUNhBZ8s&_nc_ohc=ljOVjrKDU0UAX-1hbT3&_nc_ht=scontent-hkt1-2.xx&oh=03_AVL1usRrGAj3_MF12yLBfTen9zPIyXILymUcLY0wAhvSCw&oe=6305F49C",
      },
    ]);

    return {
      slideImg,
      slide,
      autoplay: ref(true),
    };
  },
};
</script>

<style lang="scss">
.custom-caption {
  text-align: center;
  padding: 12px;
  color: white;
  background-color: rgba(0, 0, 0, 0.3);
}
.fitness {
  position: absolute;
  top: 40%;
  left: 5%;
  .slide-title {
    color: green;
    font-size: 6em;
    font-weight: bold;
  }
  .slide-subtitle {
    font-size: 2em;
  }
}
</style>
