<template>
  <NavbarComponentsView></NavbarComponentsView>
  <div class="container">

    <!-- CARD LIST -->
    <div class="row">
      <div
        class="col-xl-4 "
        v-for="item in news"
        :key="item.id"
      >
        <NuxtLink to="newss" class="components_news">
          <div class="news-card">

            <img :src="item.image" class="news-img"/>

            <div class="content">
              <h5>{{ item.title }}</h5>
              <p>{{ item.desc }}</p>
              <span>12/12/2023 11:55</span>

            </div>
          </div>
        </NuxtLink>
      </div>
    </div>


<!--    &lt;!&ndash; DETAIL &ndash;&gt;-->
<!--    <div v-else>-->
<!--      <NuxtLink to="news" class="Back"><&#45;&#45; Back</NuxtLink>-->
<!--      <div class="row training-section">-->

<!--        &lt;!&ndash; LEFT IMAGE CAROUSEL &ndash;&gt;-->
<!--        <div class="col-xl-6 position-relative">-->

<!--          <div id="trainingCarousel" class="carousel slide" data-bs-ride="carousel">-->
<!--            <div class="carousel-inner">-->

<!--              <div class="carousel-item active">-->
<!--                <img class="d-block w-100" src="../assets/Image/Group 1000004223.svg" />-->
<!--              </div>-->

<!--              <div class="carousel-item">-->
<!--                <img class="d-block w-100" src="../assets/Image/Group 1000004223.svg" />-->
<!--              </div>-->

<!--              <div class="carousel-item">-->
<!--                <img class="d-block w-100" src="../assets/Image/Group 1000004223.svg" />-->
<!--              </div>-->

<!--            </div>-->
<!--          </div>-->

<!--          &lt;!&ndash; OVERLAY TEXT &ndash;&gt;-->
<!--          <div class="carousel-overlay">-->
<!--            <div class="docs">-->
<!--              <span>📄 Document name.doc</span>-->
<!--              <span>📄 Document name.doc</span>-->
<!--            </div>-->
<!--          </div>-->

<!--        </div>-->


<!--        &lt;!&ndash; RIGHT TEXT &ndash;&gt;-->
<!--        <div class="col-xl-6 training-text">-->

<!--          <h3>Training on IT-Education</h3>-->

<!--          <p>-->
<!--            There are many variations of passages of Lorem Ipsum available, but the majority have suffered<br>-->
<!--            alteration in some form, by injected humour, or randomised words which don't look even <br>-->
<!--            slightly believable. If you are going to use a passage of Lorem Ipsum, you need to be sure<br>-->
<!--            there isn't anything embarrassing hidden in the middle of text. All the Lorem Ipsum generators<br>-->
<!--            on the Internet tend to repeat predefined chunks as necessary, making this the first true <br>-->
<!--            generator on the Internet. It uses a dictionary of over 200 Latin words, combined with a<br>-->
<!--            handful of model sentence structures, to generate Lorem Ipsum which looks reasonable. The<br>-->
<!--            generated Lorem Ipsum is therefore always free from repetition, injected humour, or non-<br>-->
<!--            characteristic words etc.-->

<!--            There are many variations of passages of Lorem Ipsum available, but the majority have suffered<br>-->
<!--            alteration in some form, by injected humour, or randomised words which don't look even <br>-->
<!--            slightly believable. If you are going to use a passage of Lorem Ipsum, you need to be sure<br>-->
<!--            there isn't anything embarrassing hidden in the middle of text. All the Lorem Ipsum generators<br>-->
<!--            on the Internet tend to repeat predefined chunks as necessary, making this the first true <br>-->
<!--            generator on the Internet. It uses a dictionary of over 200 Latin words, combined with a<br>-->
<!--            handful of model sentence structures, to generate Lorem Ipsum which looks reasonable. The<br>-->
<!--            generated Lorem Ipsum is therefore always free from repetition, injected humour, or non-<br>-->
<!--            characteristic words etc.-->

<!--          </p>-->

<!--          <div class="date">-->
<!--            12/12/2023  17:58-->
<!--          </div>-->

<!--        </div>-->

<!--      </div>-->

<!--    </div>-->

  </div>
</template>

<script setup>
import newsimg from '../assets/Image/News_img.svg'
import { ref } from 'vue'

// const selectedNews = ref(null)
const h5 = "Training on IT-Education";
const p = "It is a long established fact that a reader will" +
  "be distracted by the readable content of a" +
  " page when looking at its layout. The point of" +
  " using Lorem Ipsum is that it has a more-or-" +
  "less normal distribution of letters, as opposed" +
  " to using 'Content here, content here', making it" +
  " look like readable English. ";
const news = [
  {id:1,title:h5 ,desc:p,image:newsimg},
  {id:2,title:h5,desc:p,image:newsimg},
  {id:3,title:h5,desc:p,image:newsimg},
  {id:4,title:h5,desc:p,image:newsimg},
  {id:5,title:h5,desc:p,image:newsimg},
  {id:6,title:h5,desc:p,image:newsimg},
  {id:7,title:h5,desc:p,image:newsimg},
  {id:8,title:h5,desc:p,image:newsimg},
  {id:9,title:h5,desc:p,image:newsimg}
]
</script>

<style scoped>
.components_news{
  text-decoration: none;
}
.news-card{
  display:flex;
  gap:5px;
  cursor:pointer;
}

.news-card {
  gap:5px;
  height: 140px;
  width: 370px;
  color: white;
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.2);
  backdrop-filter: blur(12px);
  margin-bottom: 5px;
}
.news-card {
  position: relative;
  padding: 2px;
  clip-path: polygon(
    0 0,
    calc(100% - 30px) 0,
    100% 30px,
    100% 100%,
    30px 100%,
    0 calc(100% - 30px)
  );
}

.news-card::before {
  content: "";
  position: absolute;
  inset: 2px;
  clip-path: inherit;
  //z-index: -1;
}

.news-img{
  width:100px;
  height:100px;
  margin-left: 8px;
  margin-top: 15px;
  object-fit:cover;
}
.content{
  width: 90%;
  margin-top: 10px;
}
.content h5{
  font-size: 13px;
}
.content p{
  font-size: 10px;
}
.content span{
  position: absolute;
  bottom: 5px;
  font-size: 12px;
  left: 70%;

}
</style>
