<script setup>
import Heading from './heading.vue'
import IndexPage  from './IndexPage.vue';
</script>

<template>
    <div class="mainDiv container-fluid p-4">
        <div class="container contentDiv position-absolute top-50 start-50 translate-middle">
            <header>
                <div class="wrapper d-flex justify-content-center">
                    <Heading />
                </div>
            </header>
            <div>
                <IndexPage />
            </div>
        </div>
    </div>

</template>

<style scoped>
@import '../assets/mainPage.css';
</style>