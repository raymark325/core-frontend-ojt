<template>
  <div class="q-pa-lg q-ml-sm">
    <h5 class="q-mb-lg">Table</h5>
    <h6 class="q-mb-lg">Basic</h6>
    <!--  -->
    <q-table flat bordered :rows="rows" :columns="columns" row-key="name" table-header-class="bg-dark text-white" class="sticky-table-header">
      <template v-slot:body-cell-action="props">
        <q-td :props="props">
          <div class="table-menu">
            <q-btn dense icon="more_vert" flat round>
              <q-menu style="width: 100px">
                <q-list>
                  <!-- <q-item
                            :to="{ name: 'route-name-here', params: { id: props.row.id } }"
                          > -->
                  <q-item clickable v-close-popup to="">
                    <q-item-section>View</q-item-section>
                  </q-item>
                  <q-item clickable v-close-popup to="">
                    <q-item-section>Edit</q-item-section>
                  </q-item>
                  <q-item clickable v-close-popup @click="showArchiveDialog(props.row.id)">
                    <q-item-section>Archive</q-item-section>
                  </q-item>
                </q-list>
              </q-menu>
            </q-btn>
          </div>
        </q-td>
      </template>
    </q-table>
    <!--  -->
    <h6 class="q-mb-lg">Search and Scroll</h6>
    <!--  -->
    <div>
      <div class="flex justify-end q-mb-md">
        <div class="flex justify-end items-center">
          <div class="q-mr-md">Search:</div>
          <q-input outlined dense class="bg-white" />
        </div>
      </div>
      <q-table flat bordered :rows="rows" :columns="columns" row-key="name" table-header-class="bg-dark text-white" class="sticky-table-header" />
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
// TABLE
const columns = [
  {
    name: "name",
    required: true,
    label: "Dessert (100g serving)",
    align: "left",
    field: (row) => row.name,
    format: (val) => `${val}`,
    sortable: true,
  },
  { name: "calories", align: "center", label: "Calories", field: "calories" },
  { name: "fat", label: "Fat (g)", field: "fat" },
  { name: "carbs", label: "Carbs (g)", field: "carbs" },
  { name: "protein", label: "Protein (g)", field: "protein" },
  { name: "action", field: "action" },
];

const rows = [
  {
    id: 1,
    name: "Frozen Yogurt",
    calories: 159,
    fat: 6.0,
    carbs: 24,
    protein: 4.0,
  },
  {
    id: 2,
    name: "Ice cream sandwich",
    calories: 237,
    fat: 9.0,
    carbs: 37,
    protein: 4.3,
  },
  {
    id: 3,
    name: "Eclair",
    calories: 262,
    fat: 16.0,
    carbs: 23,
    protein: 6.0,
  },
  {
    id: 4,
    name: "Cupcake",
    calories: 305,
    fat: 3.7,
    carbs: 67,
    protein: 4.3,
  },
  {
    id: 5,
    name: "Gingerbread",
    calories: 356,
    fat: 16.0,
    carbs: 49,
    protein: 3.9,
  },
];

const showArchiveDialog = (id) => {
  console.log("id ", id);
};
</script>
