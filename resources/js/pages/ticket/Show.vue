<script setup>
import Layout from "@/Shared/Layout.vue";
import { setLayoutProps } from "@inertiajs/vue3";

defineOptions({ layout: Layout });
defineProps({
    currentTicket: Object,
});
setLayoutProps({
    hasSidebar: true,
});
</script>

<template>
    <!-- Page content here -->
    <p>
        {{ currentTicket.description }}
    </p>
</template>
