<template>
    <nav class="px-6 py-4 border-b border-gray-300 text-gray-600 text-sm sm:text-base md:text-md lg:text-lg xl:text-xl fixed top-0 w-full z-50 bg-white">
        <div class="container mx-auto flex justify-between items-center">
            <img src="/assets/dal.svg" class="w-full h-auto max-w-[100px] md:max-w-[150px] lg:max-w-[200px]"/>
            <ul class="lg:flex space-x-6 hidden">
                <li v-for="(items, index) in lists" :key="index" class="font-semibold">
                    <a :href="'#' + items.toLowerCase()" class="hover:text-blue-400 focus:text-blue-400">{{ items }}</a>
                </li>
            </ul>
            <button @click="toggle" class="lg:hidden"><BsList class="w-7 h-7 md:w-8 md:h-8"/></button>
        </div>
    </nav>
    <nav v-if="active" class="px-6 py-4 border-b border-gray-300 text-gray-600 text-sm sm:text-base md:text-md lg:hidden fixed top-15 w-full z-40 bg-white">
        <div class="container mx-auto">
            <ul class="space-y-6">
                <li v-for="(items, index) in lists" :key="index" class="font-semibold">
                    <a :href="'#' + items.toLowerCase()" class="hover:text-blue-400 focus:text-blue-400">{{ items }}</a>
                </li>
            </ul>
        </div>
    </nav>
</template>
<script setup>
    import { ref } from 'vue';
    import { BsList } from 'vue-icons-plus/bs';
    const lists = ref(['About', 'Characters', 'Gallery', 'Opening']);
    const active = ref(false);
    const toggle = () => { active.value = !active.value };
</script>