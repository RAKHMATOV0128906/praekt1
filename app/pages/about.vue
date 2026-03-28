<template>
  <NavbarComponentsView></NavbarComponentsView>
  <div class="container">
    <div class="row">
      <div class="col-xl-3">
        <div class="Abaut_text">
          Expand your Business<br>
          with our modern IT <br>solutions
        </div>
      </div>
      <div class="col-xl-3">
        <div class="real-container">
          <div class="vedio">
            <video src="../assets/video/vedio.mp4"/>
          </div>
          <div class="circle-wrapper">
            <svg viewBox="0 0 200 200" class="rotating-text">
              <defs>
                <path
                  id="circlePath"
                  d="M 100,100
             m -75,0
             a 75,75 0 1,1 150,0
             a 75,75 0 1,1 -150,0"
                />
              </defs>

              <text font-size="14" fill="white" letter-spacing="3">
                <textPath href="#circlePath">
                  SHOWREEL • SHOWREEL • SHOWREEL •SHOWREEL •
                </textPath>
              </text>
            </svg>
          </div>
        </div>
      </div>
        <div class="animation_Abaut">
          <div class="typing">Abaut Us</div>
        </div>
    </div>
  </div>
  <section class="Abaut_section">
    <div class="container">
      <div class="row">
        <div class="col-xl-6">
          <div class="one">
            <div class="abaut_text">
              It is a long established fact that a reader will be distracted by the readable content of a <br>
              page when looking at its layout. The point of using Lorem Ipsum is that it has a more-or-<br>
              less normal distribution of letters, as opposed to using 'Content here, content here',<br>
              making it look like readable English. Many desktop publishing packages and web page <br>
              editors now use Lorem Ipsum as their default model text, and a search for 'lorem ipsum'<br>
              will uncover many web sites still in their infancy. Various versions have evolved over the <br>
              years, sometimes by accident, sometimes on purpose (injected humour and the like).<br><br>
              It is a long established fact that a reader will be distracted by the readable content of a<br>
              page when looking at its layout. The point of using Lorem Ipsum is that it has a more-or-<br>
              less normal distribution of letters, as opposed to using 'Content here, content here',<br>
              making it look like readable English.<br><br>
              It is a long established fact that a reader will be distracted by the readable content of a <br>
              page when looking at its layout. The point of using Lorem Ipsum is that it has a more-or-<br>
              less normal distribution of letters, as opposed to using 'Content here, content here',<br>
              making it look like readable English. Many desktop publishing packages and web page <br>
              editors now use Lorem Ipsum as their default model text, and a search for 'lorem ipsum'<br>
              will uncover many web sites still in their infancy. Various versions have evolved over the <br>
              years, sometimes by accident, sometimes on purpose (injected humour and the like).<br><br>
              It is a long established fact that a reader will be distracted by the readable content of a<br>
              page when looking at its layout. The point of using Lorem Ipsum is that it has a more-or-<br>
              less normal distribution of letters, as opposed to using 'Content here, content here',<br>
              making it look like readable English.
            </div>
          </div>
        </div>
        <div class="col-xl-6">
          <section class="works">
            <h2>Our works</h2>

            <p class="desc">
              It is a long established fact that a reader will be distracted by the readable content of a page when looking at its layout. The<br>
              point of using Lorem Ipsum is that it has a more-or-less normal distribution of letters, as opposed to using 'Content here, content <br>
              here', making it look like readable English.
            </p>

            <div class="works-grid">
              <NuxtLink
                v-for="item in 9"
                :key="item"
                to="#"
                class="work-card"
              >
                <img src="~/assets/Image/Abaut_img.svg"/>

                <div class="overlay"></div>

                <div class="work-info">
                  <h3>IT Skills</h3>
                  <p>Web design, App Design</p>
                </div>
              </NuxtLink>
            </div>
          </section>
        </div>
      </div>
    </div>
  </section>
</template>
<style>
</style>
<script setup lang="ts">
</script>
