<template>
  <div class="bg-cyan-10" style="height: 190px">
    <div class="row">
      <div class="q-pa-xl col">
        <img
          alt="logo"
          src="~/assets/img/infotritionIconWhite.png"
          style="width: 130px; height: 60px; margin-left: 40px"
        />
      </div>
      <q-separator
        vertical
        size="0.35em"
        color="white"
        inset
        style="border-radius: 20px; margin-left: -15%"
      />
      <div class="column col q-pl-md" style="color: white">
        <div flat class="text-h6 q-my-xs">Home</div>
        <div flat class="text-h6 q-my-xs">About Us</div>
        <div flat class="text-h6 q-my-xs">Lifestyle</div>
        <div flat class="text-h6">BMI Calculator</div>
      </div>
      <div class="column col" style="color: white">
        <div class="justify-end text-h5 q-pt-md">Contact Us</div>
        <div class="q-my-sm row">
          <q-img
            src="~/assets/img/contactIcon.png"
            style="width: 40px; height: 30px"
          />
          <div class="text-h5 q-ml-sm">0000-000-0000</div>
        </div>
        <div flat class="row">
          <q-img
            src="~/assets/img/emailIcon.png"
            style="width: 40px; height: 30px"
          />
          <div class="text-h5 q-ml-sm">inquire@infotrition.com</div>
        </div>
      </div>
      <div class="column col" style="color: white">
        <div flat class="justify-end q-pt-md text-h5 q-ml-md">Follow Us</div>
        <div class="row">
          <q-btn flat class="justify-end">
            <q-img
              src="~/assets/img/fbIcon.png"
              style="width: 50px; height: 50px"
            />
          </q-btn>
          <q-btn flat class="justify-end">
            <q-img
              src="~/assets/img/ytIcon.png"
              style="width: 50px; height: 50px"
          /></q-btn>
          <q-btn flat class="justify-end">
            <q-img
              src="~/assets/img/whatsapp.png"
              style="width: 50px; height: 50px"
          /></q-btn>
        </div>
      </div>
    </div>
    <q-separator
      size="0.25em"
      color="white"
      inset
      style="border-radius: 20px; width: 78%"
    />
    <div class="copyright">@T-Team 2022 - All right reserved.</div>
  </div>
</template>

<script>
export default {};
</script>

<style lang="scss">
.copyright {
  margin-right: 3%;
  position: relative;
  bottom: 8%;
  float: right;
  color: white;
  font-size: 1.25em;
}
</style>
