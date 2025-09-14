<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Check images before you share them</h1>
    <p>A page for checking political images that may be fake or recycled.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Check with official sources for election information.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
