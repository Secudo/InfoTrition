<template>
  <div class="bg-yellow-4 main-card">
    <div class="row text-center flex-center">
      <q-card
        class="my-card bg-green-10 text-white col-5 q-mx-xl"
        style="
          height: 400px;
          width: 300px;
          border-radius: 30px 0px 30px 0px;
          margin-top: -3%;
        "
      >
        <div class="text-center">
          <q-avatar
            size="100px"
            font-size="52px"
            color="yellow"
            style="margin-top: -10%"
          >
            <q-avatar size="85px" font-size="52px" color="green-10">
              <img
                src="~/assets/img/contactIcon.png"
                style="width: 60px; height: 85px"
              />
            </q-avatar>
          </q-avatar>
          <q-card-section>
            <div class="text-h5">Telephone No:</div>
            <div class="text-subtitle1">0000-0000-0000</div>
            <div class="text-h5">Email:</div>
            <div class="text-subtitle1">inquire@Infotrition.com</div>
          </q-card-section>

          <q-card-action>
            <q-btn
              class="button absolute-bottom"
              label="Contact Now"
              round
              dense
          /></q-card-action>
        </div>

        <q-card-section>
          {{ lorem }}
        </q-card-section>
      </q-card>
      <q-card
        class="my-card bg-green-10 text-white col-5 q-mx-xl"
        style="
          height: 400px;
          width: 300px;
          border-radius: 30px 0px 30px 0px;
          margin-top: -3%;
        "
      >
        <div class="text-center">
          <q-avatar
            size="100px"
            font-size="52px"
            color="yellow"
            style="margin-top: -10%"
          >
            <q-avatar size="85px" font-size="52px" color="green-10">
              <img
                src="~/assets/img/bmiIcon.png"
                style="width: 60px; height: 85px"
              />
            </q-avatar>
          </q-avatar>
          <q-card-section>
            <div class="text-h5">Know Your BMI</div>
            <div class="text-subtitle1">Body Mass Index (BMI) is</div>
            <div class="text-subtitle1">used by healthcare</div>
            <div class="text-subtitle1">professionals to screen</div>
            <div class="text-subtitle1">for overweight and obese</div>
            <div class="text-subtitle1">individuals</div>
          </q-card-section>

          <q-card-action>
            <q-btn
              class="button absolute-bottom"
              @click="bmiView"
              label="Calculate Now"
              dense
            />
          </q-card-action>
        </div>
      </q-card>
      <q-card
        class="my-card bg-green-10 text-white col-5 q-mx-xl"
        style="
          height: 400px;
          width: 300px;
          border-radius: 30px 0px 30px 0px;
          margin-top: -3%;
        "
      >
        <div class="text-center">
          <q-avatar
            size="100px"
            font-size="52px"
            color="yellow"
            style="margin-top: -10%"
          >
            <q-avatar size="85px" font-size="52px" color="green-10">
              <img
                src="~/assets/img/fitnessIcon.png"
                style="width: 60px; height: 85px"
              />
            </q-avatar>
          </q-avatar>
          <q-card-section>
            <div class="text-h5">Health & Fitness</div>
            <div class="text-subtitle1">Health and fitness is the</div>
            <div class="text-subtitle1">key to a long, active and</div>
            <div class="text-subtitle1">enjoyable life.</div>
          </q-card-section>

          <q-card-action>
            <q-btn class="absolute-bottom button" label="Learn More" dense />
          </q-card-action>
        </div>

        <q-card-section>
          {{ lorem }}
        </q-card-section>
      </q-card>
    </div>
  </div>
</template>

<script>
import { defineComponent } from "vue";
import { useRouter } from "vue-router";
export default defineComponent({
  setup() {
    const router = useRouter();
    const bmiView = () => {
      router.push({
        path: "/bmi",
      });
    };

    return {
      bmiView,
    };
  },
});
</script>

<style>
.main-card {
  height: 50vh;
}
.button {
  color: black;
  background-color: white;
  border-radius: 30px;
  width: 200px;
  height: 50px;
  position: absolute;
  left: 17%;
  bottom: 5%;
}
</style>
