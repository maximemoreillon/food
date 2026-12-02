<template>
  <v-text-field
    v-model.number="value"
    type="number"
    controlVariant="stacked"
    density="compact"
    hide-details
    :step="step"
    variant="outlined"
  />
</template>

<script setup lang="ts">
const value = defineModel<number>();

const step = computed(() => {
  if (!value.value) return 1;
  const decimals = value.value.toString().split(".")?.at(1)?.length;
  if (!decimals) return 1;
  return 1 / (decimals * 10);
});
</script>
