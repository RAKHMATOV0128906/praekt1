<template>
  <section class="partners">
    <h2 class="title">Our partners</h2>

    <!-- 3 qatorli doimiy aylanuvchi Swiper -->
    <Swiper
      :modules="[Autoplay]"
      :slides-per-view="6"
      :space-between="40"
      :loop="true"
      :speed="4000"
      :autoplay="{ delay: 0, disableOnInteraction: false }"
      class="swiper-row"
    >
      <SwiperSlide v-for="(logo, i) in logos" :key="'row1-' + i">
        <div class="logo-box">
          <img :src="logo" alt="partner" />
        </div>
      </SwiperSlide>
    </Swiper>

    <Swiper
      :modules="[Autoplay]"
      :slides-per-view="6"
      :space-between="40"
      :loop="true"
      :speed="4000"
      :autoplay="{ delay: 0, reverseDirection: true, disableOnInteraction: false }"
      class="swiper-row"
    >
      <SwiperSlide v-for="(logo, i) in logos" :key="'row2-' + i">
        <div class="logo-box">
          <img :src="logo" alt="partner" />
        </div>
      </SwiperSlide>
    </Swiper>

    <Swiper
      :modules="[Autoplay]"
      :slides-per-view="6"
      :space-between="40"
      :speed="4000"
      :autoplay="{
        delay: 2000,
        disableOnInteraction: false
      }"
      :loop="true"
      class="swiper-row"
    >
      <SwiperSlide v-for="(logo, i) in logos" :key="'row3-' + i">
        <div class="logo-box">
          <img :src="logo" alt="partner" />
        </div>
      </SwiperSlide>
    </Swiper>
  </section>
</template>

<script setup>
import { Swiper, SwiperSlide } from 'swiper/vue'
import { Autoplay } from 'swiper/modules'
import 'swiper/css'
import 'swiper/css/autoplay'

import logo1 from '@/assets/Image/logo_img/Mask group (2).svg'
import logo2 from '@/assets/Image/logo_img/Mask group (3).svg'
import logo3 from '@/assets/Image/logo_img/Mask group (4).svg'

const logos = [logo1, logo2, logo3, logo1, logo2, logo3]
</script>

<style scoped>

</style>
