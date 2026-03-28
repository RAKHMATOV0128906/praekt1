<!--<template>-->
<!--  <header class="navbar">-->
<!--    <div class="container">-->

<!--      &lt;!&ndash; LOGO &ndash;&gt;-->
<!--      <NuxtLink to="/" class="logo">-->
<!--        <img src="../assets/Image/logo%20(2).svg" alt="logo" />-->
<!--      </NuxtLink>-->

<!--      &lt;!&ndash; MENU &ndash;&gt;-->
<!--      <nav class="menu">-->
<!--        <NuxtLink to="/">Home</NuxtLink>-->

<!--        <div class="select-wrapper">-->
<!--          <select @change="goTo($event)">-->
<!--            <option disabled selected>Company overview</option>-->
<!--            <option value="/about">About us</option>-->
<!--            <option value="/directions">Directions</option>-->
<!--          </select>-->
<!--        </div>-->

<!--        <div class="select-wrapper">-->
<!--          <select @change="goTo($event)">-->
<!--            <option value="/our">What we do</option>-->
<!--            <option value="/history">History</option>-->
<!--            <option value="/partners">Global partners</option>-->
<!--          </select>-->
<!--        </div>-->

<!--        <div class="select-wrapper">-->
<!--          <select @change="goTo($event)">-->
<!--            <option disabled selected>Updates</option>-->
<!--            <option value="/ourteam">Our team</option>-->
<!--            <option value="/news">News</option>-->
<!--          </select>-->
<!--        </div>-->

<!--        <div class="right">-->
<!--          <span class="lang">En | Ru | Uz</span>-->
<!--        </div>-->
<!--      </nav>-->
<!--    </div>-->

<!--    &lt;!&ndash; 🔽 PASTKI QATOR &ndash;&gt;-->
<!--    <div class="contact-wrapper">-->
<!--      <button class="contact-btn">-->
<!--        Contact us-->
<!--        <svg width="20" height="20" viewBox="0 0 24 24" fill="white">-->
<!--          <path d="M17 2H7C4.24 2 2 4.23 2 6.98V13.96C2 16.71 4.24 18.94 7 18.94H8.5C8.77 18.94 9.13 19.12 9.3 19.34L10.8 21.33C11.46 22.21 12.54 22.21 13.2 21.33L14.7 19.34C14.89 19.09 15.19 18.94 15.5 18.94H17C19.76 18.94 22 16.71 22 13.96V6.98C22 4.23 19.76 2 17 2Z"/>-->
<!--        </svg>-->
<!--      </button>-->
<!--    </div>-->
<!--  </header>-->
<!--</template>-->

<!--<style>-->
<!--/* NAVBAR */-->
<!--.navbar {-->
<!--  position: relative; /* MUHIM */-->
<!--  padding: 20px 30px 40px; /* pastga joy ochamiz */-->
<!--  color: white;-->
<!--}-->

<!--/* CONTAINER */-->
<!--.container {-->
<!--  display: flex;-->
<!--  justify-content: space-between;-->
<!--  align-items: center;-->
<!--}-->

<!--/* LOGO */-->
<!--.logo img {-->
<!--  height: 40px;-->
<!--}-->

<!--/* MENU */-->
<!--.menu {-->
<!--  padding-left: 30px;-->
<!--  display: flex;-->
<!--  gap: 10px;-->
<!--  align-items: center;-->
<!--}-->

<!--.menu a {-->
<!--  color: white;-->
<!--  text-decoration: none;-->
<!--}-->

<!--/* SELECT WRAPPER */-->
<!--.select-wrapper {-->
<!--  position: relative;-->
<!--}-->

<!--/* CUSTOM ARROW */-->
<!--.select-wrapper::after {-->
<!--  content: "▾";-->
<!--  position: absolute;-->
<!--  right:2px;-->
<!--  top: 50%;-->
<!--  transform: translateY(-50%);-->
<!--  color: white;-->
<!--  pointer-events: none;-->
<!--}-->

<!--/* SELECT GLASS STYLE */-->
<!--select {-->
<!--  color: white;-->
<!--  padding: 6px 30px 6px 10px;-->
<!--  cursor: pointer;-->
<!--  outline: none;-->
<!--  appearance: none;-->
<!--  -webkit-appearance: none;-->
<!--  -moz-appearance: none;-->
<!--}-->
<!--/* RIGHT */-->
<!--.right {-->
<!--  display: flex;-->
<!--  align-items: center;-->
<!--  gap: 10px;-->
<!--}-->
<!--.contact-wrapper {-->
<!--  margin-top: 10px;-->
<!--  display: flex;-->
<!--  justify-content: flex-end; /* o‘ngga */-->
<!--}-->

<!--/* button */-->
<!--.contact-btn {-->
<!--  position: absolute;-->
<!--  right: 50px;-->
<!--  bottom: -20px;-->

<!--  display: flex;-->
<!--  align-items: center;-->
<!--  gap: 5px;-->

<!--  background: rgba(255,255,255,0.05);-->
<!--  border: 1px solid rgba(255,255,255,0.2);-->
<!--  backdrop-filter: blur(12px);-->

<!--  padding: 10px 16px;-->
<!--  border-radius: 10px;-->
<!--  color: white;-->
<!--  cursor: pointer;-->
<!--}-->
<!--</style>-->

<!--<script setup>-->
<!--import { useRouter } from 'vue-router'-->

<!--const router = useRouter()-->

<!--const goTo = (e) => {-->
<!--  const value = e.target.value-->
<!--  if (value) {-->
<!--    router.push(value)-->
<!--  }-->
<!--}-->
<!--</script>-->
<template>
  <header class="navbar">
    <div class="container">

      <!-- LOGO -->
      <NuxtLink to="/" class="logo">
        <img src="../assets/Image/logo%20(2).svg" alt="logo" />
      </NuxtLink>

      <!-- BURGER -->
      <div class="burger" @click="toggleMenu">
        ☰
      </div>

      <!-- MENU -->
      <nav :class="['menu', { active: isOpen }]">
        <NuxtLink to="/">Home</NuxtLink>

        <div class="select-wrapper">
          <select @change="goTo">
            <option disabled selected>Company overview</option>
            <option value="/about">About us</option>
            <option value="/directions">Directions</option>
          </select>
        </div>

        <div class="select-wrapper">
          <select @change="goTo">
            <option value="/our">What we do</option>
            <option value="/history">History</option>
            <option value="/partners">Global partners</option>
          </select>
        </div>

        <div class="select-wrapper">
          <select @change="goTo">
            <option disabled selected>Updates</option>
            <option value="/ourteam">Our team</option>
            <option value="/news">News</option>
          </select>
        </div>

        <div class="right">
          <span class="lang">En | Ru | Uz</span>
        </div>

        <!-- MOBILE CONTACT -->
        <button class="contact-btn mobile-btn">
          Contact us
        </button>
      </nav>
    </div>

    <!-- DESKTOP CONTACT -->
    <div class="contact-wrapper">
      <button class="contact-btn desktop-btn">
        Contact us
        <svg width="20" height="20" viewBox="0 0 24 24" fill="white">
          <path d="M17 2H7C4.24 2 2 4.23 2 6.98V13.96C2 16.71 4.24 18.94 7 18.94H8.5C8.77 18.94 9.13 19.12 9.3 19.34L10.8 21.33C11.46 22.21 12.54 22.21 13.2 21.33L14.7 19.34C14.89 19.09 15.19 18.94 15.5 18.94H17C19.76 18.94 22 16.71 22 13.96V6.98C22 4.23 19.76 2 17 2Z"/>
        </svg>
      </button>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const isOpen = ref(false)

const toggleMenu = () => {
  isOpen.value = !isOpen.value
}

const goTo = (e) => {
  const value = e.target.value
  if (value) {
    router.push(value)
    isOpen.value = false
  }
}
</script>

<style scoped>
/* NAVBAR */
.navbar {
  z-index: 1;
  position: relative;
  padding: 20px;
  color: white;
}

/* CONTAINER */
.container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* LOGO */
.logo img {
  height: 40px;
}

/* BURGER */
.burger {
  display: none;
  font-size: 26px;
  cursor: pointer;
}

/* MENU */
.menu {
  display: flex;
  gap: 15px;
  align-items: center;
}

.menu a {
  color: white;
  text-decoration: none;
}

/* SELECT */
.select-wrapper {
  position: relative;
}

.select-wrapper::after {
  content: "▾";
  position: absolute;
  right: 5px;
  top: 50%;
  transform: translateY(-50%);
  color: white;
  pointer-events: none;
}

select {
  color: white;
  padding: 6px 25px 6px 10px;
  background: transparent;
  border: none;
  outline: none;
  cursor: pointer;
}

/* RIGHT */
.right {
  display: flex;
  align-items: center;
}

/* CONTACT */
.contact-wrapper {
  display: flex;
  justify-content: flex-end;
  margin-top: 10px;
}

.contact-btn {
  display: flex;
  align-items: center;
  gap: 5px;

  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.2);
  backdrop-filter: blur(12px);

  padding: 10px 16px;
  border-radius: 10px;
  color: white;
  cursor: pointer;
}

/* MOBILE BUTTON */
.mobile-btn {
  display: none;
}

/* ===================== */
/* 📱 MOBILE */
/* ===================== */
@media (max-width: 768px) {

  .burger {
    display: block;
  }

  .menu {
    position: absolute;
    top: 70px;
    left: 0;
    width: 100%;

    flex-direction: column;
    background: #111;
    padding: 20px;

    display: none;
  }

  .menu.active {
    display: flex;
  }

  .right {
    width: 100%;
    justify-content: center;
  }

  .desktop-btn {
    display: none;
  }

  .mobile-btn {
    display: block;
    width: 100%;
    margin-top: 10px;
  }
}
</style>
