<script setup lang="ts">
defineProps<{
  quote: string;
  attribution?: string;
}>();
</script>

<template>
  <blockquote class="edison-quote">
    <p>{{ quote }}</p>
    <cite v-if="attribution">— {{ attribution }}</cite>
  </blockquote>
</template>

<style scoped>
.edison-quote {
  border-top: 1px solid #1A1A1A;
  border-bottom: 1px solid #1A1A1A;
  padding: 1.25rem 0;
  margin: 1rem 0;
  max-width: 50ch;
}
.edison-quote p {
  font-family: Fraunces, serif;
  font-style: italic;
  font-weight: 500;
  font-size: 1.5rem;
  line-height: 1.3;
  color: #B84628;
  margin: 0 0 0.5rem;
}
.edison-quote cite {
  font-family: 'JetBrains Mono', monospace;
  font-style: normal;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  color: #6C6A63;
}
</style>
