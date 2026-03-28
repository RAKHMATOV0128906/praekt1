
<template>
  <NavbarComponentsView></NavbarComponentsView>
  <div class="container">
        <div class="our_history">
          <h2>Our History</h2>
        </div>
        <button class="contact-btn" @click="openModal">
          Contact us
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M17 2H7C4.24 2 2 4.23 2 6.98V12.96V13.96C2 16.71 4.24 18.94 7 18.94H8.5C8.77 18.94 9.13 19.12 9.3 19.34L10.8 21.33C11.46 22.21 12.54 22.21 13.2 21.33L14.7 19.34C14.89 19.09 15.19 18.94 15.5 18.94H17C19.76 18.94 22 16.71 22 13.96V6.98C22 4.23 19.76 2 17 2ZM8 12C7.44 12 7 11.55 7 11C7 10.45 7.45 10 8 10C8.55 10 9 10.45 9 11C9 11.55 8.56 12 8 12ZM12 12C11.44 12 11 11.55 11 11C11 10.45 11.45 10 12 10C12.55 10 13 10.45 13 11C13 11.55 12.56 12 12 12ZM16 12C15.44 12 15 11.55 15 11C15 10.45 15.45 10 16 10C16.55 10 17 10.45 17 11C17 11.55 16.56 12 16 12Z" fill="white"/>
          </svg>
        </button>

  </div>
  <div class="page">
    <!-- OUR HISTORY -->
    <section class="history">

      <div  class="cards_history">
        <div
          class="card_history"
          v-for="(i,index) in 4"
          :key="i"
          :class="index % 2 === 0 ? 'left' : 'right'"
        >
          <!-- MUHIM WRAPPER -->
          <div class="card_inner">
            <img src="../assets/Image/News_img.svg" />
            <h5>22-November</h5>
            <p>
              It is a long established fact that a reader will be<br>
              distracted by the readable content of a page when<br>
              looking at its layout. The point of using Lorem <br>
              Ipsum is that it has a more-or-less normal <br>
              distribution of letters, as opposed to using 'Content<br>
              here, content here', making it look like readable<br> English.
            </p>
            <NuxtLink to="ourhistory" class="components_historiy">View more

              <svg  class="strelka"  width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M12.0243 4.94165L17.0827 9.99998L12.0243 15.0583M2.91602 9.99998H16.941" stroke="white" stroke-width="1.5" stroke-miterlimit="10" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>

            </NuxtLink>
          </div>
        </div>
      </div>

    </section>
    <!-- CONTACT MODAL -->
    <div v-if="showModal" class="contact-overlay">

      <div class="contact-box">

        <button class="close-btn" @click="closeModal">✕</button>

        <div class="contact-grid">

          <div class="form">
            <h3>Contact us</h3>

            <input type="text" placeholder="Full name" >

            <div class="row">
              <div class="col-xl-6">
                <input type="number" placeholder="Phone number" >
              </div>
              <div class="col-xl-6">
                <input type="email" placeholder="Email" >
              </div>
            </div>

            <textarea placeholder="Message" class="textarea"></textarea>

            <button class="send">Send</button>
          </div>

          <div class="hisstory_map">
            <iframe
              src="https://maps.google.com/maps?q=tashkent&t=&z=13&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
            ></iframe>
          </div>

        </div>

      </div>

    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const showModal = ref(false)

const openModal = () => showModal.value = true
const closeModal = () => showModal.value = false

</script>

<style>

//--------
.row{
  display:flex;
  gap:10px;
}


</style>
