<script setup>
import Navbar from './components/Navbar.vue';
import Footer from './components/Footer.vue';
import section1Home from './components/section1-home.vue';
import section2 from './components/section2-home.vue';
import section3 from './components/section3-home.vue';
</script>

<template>
  <Navbar></Navbar>
  <section1Home></section1Home><br>
  <section2></section2>
  <section3></section3>
  <Footer></Footer>
</template>

<style>
*{
    padding: 0;
    margin: 0;
    box-sizing: border-box;
}
</style>