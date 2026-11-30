<script setup lang="ts">
import { withoutTrailingSlash } from 'ufo';

// The banner shows on every page of the ZKsync Era and EraVM sections,
// including pages added to them later, and nowhere else.
const eraSections = ['/zksync-network/zksync-era', '/zksync-protocol/era-vm'];

const route = useRoute();
const visible = computed(() => {
  const path = withoutTrailingSlash(route.path);
  return eraSections.some((section) => path === section || path.startsWith(`${section}/`));
});
</script>

<template>
  <UAlert
    v-if="visible"
    class="mt-8"
    icon="i-heroicons-exclamation-triangle"
    color="amber"
    variant="subtle"
    title="The EraVM execution environment is going to be retired"
  >
    <template #description>
      Within the next six months, chains running EraVM will begin a transition. EraVM's successor is ZKsync Atlas, and
      all new protocol development happens there. For EraVM, that means security maintenance. Read more in
      <NuxtLink
        to="https://www.zksync.io/blog/eravm-security-update"
        class="font-semibold underline"
        >Hardening EraVM: New Security Measures and the Transition Ahead</NuxtLink
      >
      (published Sep 4, 2026).
    </template>
  </UAlert>
</template>
