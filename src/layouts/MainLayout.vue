<template>
  <q-layout style="height: 300vh">
    <HeaderView />
    <SlidingPage />
    <NutritionCard />
    <AboutUs />
    <LifeStyle />
    <FooterView />
  </q-layout>
</template>

<script>
import { defineComponent, ref } from "vue";
import SlidingPage from "src/components/MainPage/SlidingPage.vue";
import NutritionCard from "src/components/MainCard/NutritionCard.vue";
import AboutUs from "../components/About/AboutUs.vue";
import LifeStyle from "../components/MyLifeStyle/LifeStyle.vue";
import FooterView from "../components/FooterView/FooterView.vue";
import HeaderView from "src/components/Header/HeaderView.vue";

export default defineComponent({
  name: "MainLayout",
  setup() {
    return {};
  },
  components: {
    SlidingPage,
    NutritionCard,
    AboutUs,
    LifeStyle,
    FooterView,
    HeaderView,
  },
});
</script>
