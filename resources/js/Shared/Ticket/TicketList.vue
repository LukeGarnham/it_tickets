<script setup>
import { Link, router, usePage } from "@inertiajs/vue3";
import { computed, ref, watch } from "vue";
import Pagination from "@/Shared/Pagination.vue";
import StatusBadge from "@/Shared/Ticket/StatusBadge.vue";
import RightChevron from "../Icons/RightChevron.vue";
import debounce from "lodash/debounce";

const page = usePage();
const tickets = computed(() => page.props.tickets ?? []);
const currentTicket = computed(() => page.props.currentTicket);
let filters = computed(() => page.props.filters ?? {});
let search = ref(filters.value.search ?? "");
watch(
    search,
    debounce((value) => {
        router.get(
            "/tickets",
            { search: value },
            {
                preserveState: true, // preserveState prevents Vue components from resetting/remounting.
                replace: true, // replace ensures that each time the query string changes, we replace the new entry in the history stack (so hitting back btn doesn't cycle back through search string)
            },
        );
    }, 500),
);

defineProps({
    isSidebar: Boolean,
});
</script>

<template>
    <div>
        <div
            class="w-auto"
            :class="{
                'w-full sticky top-0 bg-base-200 p-2 z-10': isSidebar,
                'mb-4': !isSidebar,
            }"
        >
            <label class="input">
                <svg
                    class="h-[1em] opacity-50"
                    xmlns="http://www.w3.org/2000/svg"
                    viewBox="0 0 24 24"
                >
                    <g
                        stroke-linejoin="round"
                        stroke-linecap="round"
                        stroke-width="2.5"
                        fill="none"
                        stroke="currentColor"
                    >
                        <circle cx="11" cy="11" r="8"></circle>
                        <path d="m21 21-4.3-4.3"></path>
                    </g>
                </svg>
                <input
                    v-model="search"
                    id="ticket-search"
                    type="search"
                    required
                    placeholder="Search"
                />
            </label>
        </div>
        <ul
            class="list w-full max-w-4xl bg-base-200 overflow-visible"
            :class="{
                'rounded-box shadow-md': !isSidebar,
                'px-1': isSidebar,
            }"
        >
            <li
                v-for="ticket in tickets.data"
                :key="ticket.id"
                class="bg-base-200 hover:shadow-xl hover:scale-102 duration-150 ease-in-out"
            >
                <Link
                    :href="`/tickets/${ticket.id}?page=${tickets.current_page}`"
                    :class="{
                        'active bg-primary': currentTicket?.id === ticket.id,
                        'px-1 py-2': isSidebar,
                    }"
                    class="list-row @container"
                    preserve-scroll
                >
                    <div class="list-col-grow">
                        <StatusBadge
                            class="@md:hidden mb-2"
                            :ticket-status="ticket.status"
                        />
                        <div>{{ ticket.formatted_id }}: {{ ticket.title }}</div>
                        <div
                            class="text-xs uppercase font-semibold opacity-60"
                            v-if="!isSidebar"
                        >
                            {{ ticket.description_trimmed }}
                        </div>
                    </div>
                    <div
                        class="flex justify-end items-center gap-3"
                        v-if="!isSidebar"
                    >
                        <StatusBadge
                            class="hidden @md:block"
                            :ticket-status="ticket.status"
                        />
                        <RightChevron
                            class="size-[1.2em] hidden @md:block"
                            aria-label="Select ticket"
                        />
                    </div>
                </Link>
            </li>
        </ul>
        <div
            :class="{
                'sticky bottom-0 flex justify-center items-end bg-base-200 py-2 px-0':
                    isSidebar,
                'mt-4': !isSidebar,
            }"
        >
            <Pagination
                :links="tickets.links"
                :preserveScroll="true"
                class="flex justify-center"
                :class="{ 'mb-2': isSidebar }"
            />
        </div>
    </div>
</template>
