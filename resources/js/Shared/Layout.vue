<script setup>
import Nav from "./Nav.vue";
import TicketList from "@/Shared/Ticket/TicketList.vue";

defineProps({
    hasSidebar: Boolean,
});
</script>
html
<template>
    <div v-if="hasSidebar">
        <div class="drawer lg:drawer-open">
            <input id="my-drawer-1" type="checkbox" class="drawer-toggle" />
            <div class="drawer-content">
                <header class="sticky top-0 right-0 left-0 z-10">
                    <Nav :is-sidebar="true" />
                </header>
                <main class="my-4 md:my-6 mx-2 md:mx-4">
                    <slot></slot>
                </main>
                <footer></footer>
            </div>
            <div class="drawer-side" scroll-region>
                <label
                    for="my-drawer-1"
                    aria-label="close sidebar"
                    class="drawer-overlay"
                ></label>
                <TicketList
                    class="grid grid-rows-[auto_auto_1fr] h-full bg-base-200 w-80"
                    :is-sidebar="true"
                />
            </div>
        </div>
    </div>
    <div v-else>
        <header class="sticky top-0 right-0 left-0 z-10">
            <Nav />
        </header>
        <main class="my-4 md:my-6 mx-2 md:mx-4">
            <slot></slot>
        </main>
        <footer></footer>
    </div>
</template>
