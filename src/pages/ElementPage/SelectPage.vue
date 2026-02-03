<template>
  <div class="q-pa-lg">
    <h5 class="q-mb-lg q-ml-sm">Select Field</h5>
    <div class="row">
      <div class="col-6 q-px-sm">
        <label>Select <span class="text-red">*</span></label>
        <q-select outlined dense v-model="form.select" :options="options" class="q-mt-sm" :rules="[(val) => !!val || 'Field is required']" />
      </div>
      <!--  -->
      <div class="col-6 q-px-sm">
        <label>Select and Search <span class="text-red">*</span></label>
        <q-select
          use-input
          outlined
          dense
          v-model="form.select"
          :options="searchOptions"
          option-label="title"
          option-value="id"
          input-debounce="500"
          hide-selected
          hide-dropdown-icon
          fill-input
          map-options
          emit-value
          @filter="filterOptions"
          :rules="[(val) => !!val || 'Field is required']"
          class="q-mt-sm"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
// For demonstration purposes only, please use the API from axios.js in real tasks.
import axios from "axios";

let form = ref({
  select: null,
});

let options = ref(["Google", "Facebook", "Twitter", "Apple", "Oracle"]);
let searchOptions = ref([]);

// Filter options based on user input
const filterOptions = (val, update, abort) => {
  if (val) {
    axios
      .get(`https://jsonplaceholder.typicode.com/todos?title_like=${val}`)
      .then((response) => {
        if (response.status === 200) {
          update(() => {
            searchOptions.value = response.data;
          });
        }
      })
      .catch((error) => {
        console.log(error);
      });
  }
};
</script>
