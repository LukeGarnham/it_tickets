<script setup>
import Layout from "@/Shared/Layout.vue";
import TicketList from "@/Shared/Ticket/TicketList.vue";

defineOptions({ layout: Layout });
</script>

<template>
    <TicketList class="grid justify-items-center my-4 md:my-6 relative" />
</template>
