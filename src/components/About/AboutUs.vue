<template>
  <div class="main-about">
    <div class="title q-pa-lg">About Us</div>
    <div style="margin-left: 40%; margin-right: auto">
      <q-avatar size="400px">
        <q-img src="~/assets/img/infotritionIcon.png" />
      </q-avatar>
    </div>
    <div
      style="width: 50%; margin-left: auto; margin-right: auto"
      class="q-mt-xl"
    >
      <p style="font-weight: bold; font-size: 2em">
        Infotrition
        <span
          >is a web base automated health adviser base on the user's Body Mass
          Index (BMI) and previous medical records. Users will know their body
          status if they are overweight, normal, and underweight. The system
          will automatically suggest a healty prescription to the users, that
          guides them to have a healthy lifestyle.</span
        >
      </p>
    </div>
  </div>
</template>

<script>
export default {
  name: "aboutUs",
};
</script>

<style lang="scss">
.main-about {
  width: fit-content;
  height: 30% !important;
}
.title {
  color: green;
  font-size: 6em;
  font-weight: bold;
  font-family: "Segoe UI";
}
.avatar {
  // position: absolute;
  // margin-left: 27%;
}
</style>
