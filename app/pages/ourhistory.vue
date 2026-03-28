

<template>
  <div class="baks">
    <NuxtLink to="history" class="Back">
      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M7.97533 4.94168L2.91699 10L7.97533 15.0583M17.0837 10H3.05866" stroke="white" stroke-width="1.5" stroke-miterlimit="10" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
      Back
    </NuxtLink>
  </div>
  <div class="container">
    <!-- DETAIL -->
      <div class="row training-section">
        <!-- LEFT IMAGE CAROUSEL -->
        <div class="col-xl-6 position-relative">

          <div id="trainingCarousel" class="carousel slide" data-bs-ride="carousel">
            <div class="carousel-inner">

              <div class="carousel-item active">
                <img class="d-block w-100" src="../assets/Image/Group 1000004223.svg" />
              </div>

              <div class="carousel-item">
                <img class="d-block w-100" src="../assets/Image/Group 1000004223.svg" />
              </div>

              <div class="carousel-item">
                <img class="d-block w-100" src="../assets/Image/Group 1000004223.svg" />
              </div>

            </div>
          </div>

          <!-- OVERLAY TEXT -->
          <div class="carousel-overlay">
            <div class="docs">
              <span>📄 Document name.doc</span>
              <span>📄 Document name.doc</span>
            </div>
          </div>

        </div>


        <!-- RIGHT TEXT -->
        <div class="col-xl-6 training-text">

          <h3>Training on IT-Education</h3>

          <p>
            There are many variations of passages of Lorem Ipsum available, but the majority have suffered<br>
            alteration in some form, by injected humour, or randomised words which don't look even <br>
            slightly believable. If you are going to use a passage of Lorem Ipsum, you need to be sure<br>
            there isn't anything embarrassing hidden in the middle of text. All the Lorem Ipsum generators<br>
            on the Internet tend to repeat predefined chunks as necessary, making this the first true <br>
            generator on the Internet. It uses a dictionary of over 200 Latin words, combined with a<br>
            handful of model sentence structures, to generate Lorem Ipsum which looks reasonable. The<br>
            generated Lorem Ipsum is therefore always free from repetition, injected humour, or non-<br>
            characteristic words etc.

            There are many variations of passages of Lorem Ipsum available, but the majority have suffered<br>
            alteration in some form, by injected humour, or randomised words which don't look even <br>
            slightly believable. If you are going to use a passage of Lorem Ipsum, you need to be sure<br>
            there isn't anything embarrassing hidden in the middle of text. All the Lorem Ipsum generators<br>
            on the Internet tend to repeat predefined chunks as necessary, making this the first true <br>
            generator on the Internet. It uses a dictionary of over 200 Latin words, combined with a<br>
            handful of model sentence structures, to generate Lorem Ipsum which looks reasonable. The<br>
            generated Lorem Ipsum is therefore always free from repetition, injected humour, or non-<br>
            characteristic words etc.

          </p>

          <div class="date">
            12/12/2023  17:58
          </div>

        </div>
      </div>

  </div>
</template>


<script setup lang="ts">
</script>
