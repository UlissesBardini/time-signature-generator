<script setup lang="ts">
import type { TimeSignature } from "../types/timeSignature";

const props = defineProps<{
  timeSignature: TimeSignature;
}>();

const unicodeDigits = [ "\uE080", "\uE081", "\uE082", "\uE083", "\uE084", "\uE085", "\uE086", "\uE087", "\uE088", "\uE089" ];

function getNumberUnicodeString(number: number): string {
  return number.toString().split("").map(digit => unicodeDigits[parseInt(digit)]).join("");
}
</script>

<template>
  <div class="time-signature">
    <div class="numerator">{{ getNumberUnicodeString(props.timeSignature.numerator) }}</div>
    <div class="denominator">{{ getNumberUnicodeString(props.timeSignature.denominator) }}</div>
  </div>
</template>

<style scoped>
.time-signature {
  font-size: 6rem;
  font-family: Bravura;
  color: black;
  user-select: none;
  font-size-adjust: 0.8;
}

.time-signature.numerator {
  color: var(--color-primary);
}

.time-signature.denominator {
  color: var(--color-secondary);
}
</style>  