<template>
  <q-header style="background-color: transparent; font-weight: bolder" reveal>
    <q-toolbar>
      <q-toolbar-title
        class="q-pa-md q-ml-md"
        style="color: black; font-family: 'Sage UI'; font-size: 3vh"
      >
        <img
          alt="logo"
          src="~/assets/img/infotritionIcon.png"
          style="width: 120px; height: 60px"
        />
      </q-toolbar-title>

      <div
        style="color: black; font-family: 'san-serif'; font-size: 2vh"
        class="row"
      >
        <q-btn @click="home" flat class="q-mx-lg">Home</q-btn>
        <q-btn flat class="q-mx-lg">About Us</q-btn>
        <q-btn flat class="q-mx-lg">Lifestyle</q-btn>
        <q-btn @click="bmi" flat class="q-mx-lg">BMI Calculation</q-btn>
      </div>
    </q-toolbar>
  </q-header>
</template>

<script>
import { useRouter } from "vue-router";
export default {
  setup() {
    const router = useRouter();
    const home = () => {
      router.push({
        path: "/",
      });
    };
    const bmi = () => {
      router.push({
        path: "/bmi",
      });
    };
    return {
      home,
      bmi,
    };
  },
};
</script>

<style></style>
