<script setup lang="ts">
import { useBetslipStore } from '@/stores/betslip';

const { betslip } = useBetslipStore()

</script>

<template>
  <pre>{{ betslip }}</pre>
</template>

<style>


</style>


