<template>
  <q-layout>
    <HeaderView />
    <SlidingPage />
    <div class="life bg-yellow-4">
      <div class="title q-pa-lg">Know Your BMI</div>
      <div class="subTitle q-pa-lg">
        The body mass index (BMI) is a measure that uses your height and weight
        to work out if yout weight is healthy.
      </div>
      <div class="row">
        <q-card
          class="my-card bg-green-10 text-white col-5 q-mx-xl"
          style="height: 100%; width: 60%; border-radius: 30px"
        >
          <div class="text-h5 text-center q-pa-xl">
            Body Mass Index(BMI) Metric
          </div>
          <div
            class="q-pa-xl bg-green-8"
            style="
              width: 75%;
              margin-left: auto;
              margin-right: auto;
              border-radius: 20px;
            "
          >
            <q-card-section>
              <q-form @submit.prevent="calculate">
                <div class="row q-my-lg">
                  <div class="text-h5">Height</div>
                  <q-input
                    class="col q-ml-lg text-h6"
                    style="width: 100%"
                    outlined
                    v-model.number="height"
                    placeholder="height (cm)"
                  />
                </div>
                <div class="row q-my-lg">
                  <div class="text-h5">Weight</div>
                  <q-input
                    class="col q-ml-lg text-h6"
                    style="width: 100%"
                    outlined
                    v-model.number="weight"
                    placeholder="Weight (kg)"
                  />
                </div>
                <q-btn color="primary" type="submit">calculate</q-btn>
              </q-form>
            </q-card-section>
          </div>
          <div
            class="q-pa-xl q-mt-lg bg-green-8"
            style="
              width: 75%;
              margin-left: auto;
              margin-right: auto;
              border-radius: 20px;
            "
          >
            <q-card-section>
              <div class="row text-h4">
                Your Body Mass Index (BMI) is: {{ bmi }}
              </div>
            </q-card-section>
          </div>
          <q-card-section>
            {{ lorem }}
          </q-card-section>
        </q-card>
        <div class="col">
          <q-img
            src="~/assets/img/standing-human-body-silhouette.png"
            :ratio="1"
          />
        </div>
      </div>
    </div>

    <div class="life">
      <div class="title q-pa-lg">Results and Suggestion</div>

      <div class="row">
        <div class="text-h4 q-pa-xl">
          The internationally recognized cut-off BMI values for adults are as
          follows: underweight ( 18.5), normal weight (18.5 – 24.9), overweight
          (25 – 29.9) and obese (≥ 30). The obese category is further broken
          down by BMI into class I (30.0 – 34.9), class II (35.0 – 39.9) and
          class III 40).
        </div>
      </div>
    </div>
    <FooterView />
  </q-layout>
</template>

<script>
import { defineComponent, ref } from "vue";
import HeaderView from "src/components/Header/HeaderView.vue";
import SlidingPage from "src/components/MainPage/SlidingPage.vue";
import FooterView from "src/components/FooterView/FooterView.vue";

export default defineComponent({
  components: { HeaderView, SlidingPage, FooterView },

  setup() {},
  data() {
    return {
      height: "",
      weight: "",
      bmi: 0,
    };
  },
  computed: {
    formValid() {
      const { height, weight } = this;
      return +height > 0 && +weight > 0;
    },
  },
  methods: {
    calculate() {
      if (!this.formValid) {
        return;
      }
      const { height, weight } = this;
      this.bmi = (weight / height ** 2) * 10000; // Metric
      // this.bmi = (weight / height ** 2) * 703; // Imperial
    },
  },
});
</script>

<style lang="scss">
.life {
  height: 100% !important;
  padding-bottom: 5%;
}
.title {
  color: green;
  font-size: 6em;
  font-weight: bold;
  font-family: "Segoe UI";
}
.subTitle {
  font-size: 2em;
  font-family: "Segoe UI";
}
</style>
