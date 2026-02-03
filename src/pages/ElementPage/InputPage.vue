<template>
  <div class="q-pa-lg">
    <h5 class="q-mb-lg q-ml-sm">Input Field</h5>
    <div class="row">
      <div class="col-3 q-px-sm">
        <label>Text <span class="text-red">*</span></label>
        <q-input outlined v-model="form.input_text" dense class="q-mt-sm" :rules="[(val) => !!val || 'Field is required']" />
      </div>
      <!--  -->
      <div class="col-3 q-px-sm">
        <label>Date <span class="text-red">*</span></label>
        <q-input outlined v-model="form.input_date" dense class="q-mt-sm" :rules="[(val) => !!val || 'Field is required']">
          <template v-slot:append>
            <q-icon name="event" class="cursor-pointer">
              <q-popup-proxy ref="qDateProxy" transition-show="scale" transition-hide="scale">
                <q-date minimal v-model="form.input_date" @update:model-value="() => $refs.qDateProxy.hide()" mask="YYYY-MM-DD" />
              </q-popup-proxy>
            </q-icon>
          </template>
        </q-input>
      </div>
      <!--  -->
      <div class="col-3 q-px-sm">
        <label>Date and Time <span class="text-red">*</span></label>
        <q-input outlined v-model="form.input_date" dense class="q-mt-sm" :rules="[(val) => !!val || 'Field is required']">
          <template v-slot:prepend>
            <q-icon name="event" class="cursor-pointer">
              <q-popup-proxy cover transition-show="scale" transition-hide="scale">
                <q-date v-model="form.input_date" mask="YYYY-MM-DD HH:mm" color="dark">
                  <div class="row items-center justify-end">
                    <q-btn v-close-popup label="Close" color="primary" flat />
                  </div>
                </q-date>
              </q-popup-proxy>
            </q-icon>
          </template>

          <template v-slot:append>
            <q-icon name="access_time" class="cursor-pointer">
              <q-popup-proxy cover transition-show="scale" transition-hide="scale">
                <q-time v-model="form.input_date" mask="YYYY-MM-DD HH:mm" format24h color="dark">
                  <div class="row items-center justify-end">
                    <q-btn v-close-popup label="Close" color="primary" flat />
                  </div>
                </q-time>
              </q-popup-proxy>
            </q-icon>
          </template>
        </q-input>
      </div>
      <!--  -->
      <div class="col-3 q-px-sm">
        <label>File <span class="text-red">*</span></label>
        <q-file outlined v-model="form.input_file" dense class="q-mt-sm" :rules="[(val) => !!val || 'Field is required']">
          <template v-slot:append>
            <q-icon name="upload" />
          </template>
        </q-file>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

let form = ref({
  input_text: null,
  input_date: null,
  input_file: null,
});
</script>
