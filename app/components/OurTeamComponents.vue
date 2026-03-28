<!--////////////tugallamagan/////////////////////-->

<!--<template>-->
<!--&lt;!&ndash; <div class="container">&ndash;&gt;-->
<!--   <div class="card_team">-->
<!--     <div class="card-inner">-->

<!--       <div class="card-front">-->
<!--         <img :src="member.image" />-->
<!--         <div class="info">-->
<!--           <h3>{{ member.name }}</h3>-->
<!--           <p>{{ member.role }}</p>-->
<!--         </div>-->
<!--       </div>-->

<!--       <div class="card-back">-->
<!--         <h3>{{ member.name }}</h3>-->
<!--         <p>{{ member.description }}</p>-->
<!--       </div>-->
<!--     </div>-->
<!--   </div>-->
<!--&lt;!&ndash; </div>&ndash;&gt;-->
<!--</template>-->

<!--<script setup>-->
<!--defineProps({-->
<!--  member: Object-->
<!--})-->
<!--</script>-->

<!--<style scoped>-->
<!--.card_team{-->
<!--  margin-bottom: 30px;-->
<!--  width:180px;-->
<!--  height:260px;-->
<!--  perspective:1000px;-->
<!--}-->

<!--.card-inner{-->
<!--  width:180px;-->
<!--  height:240px;-->
<!--  position:relative;-->
<!--  transform-style:preserve-3d;-->
<!--  transition:2s;-->
<!--}-->

<!--.card_team:hover .card-inner{-->
<!--  transform:rotateY(180deg);-->
<!--}-->

<!--.card-front,-->
<!--.card-back{-->
<!--  position:absolute;-->
<!--  width:100%;-->
<!--  height:100%;-->
<!--  backface-visibility:hidden;-->
<!--  overflow:hidden;-->

<!--  clip-path: polygon(-->
<!--    0 0,-->
<!--    calc(100% - 25px) 0,-->
<!--    100% 25px,-->
<!--    100% 100%,-->
<!--    25px 100%,-->
<!--    0 calc(100% - 25px)-->
<!--  );-->
<!--}-->

<!--.card-front img{-->
<!--  width:100%;-->
<!--  height:100%;-->
<!--  object-fit:cover;-->
<!--}-->

<!--.card-front .info{-->
<!--  position:absolute;-->
<!--  bottom:10px;-->
<!--  left:10px;-->
<!--  color:white;-->
<!--}-->

<!--.card-back{-->
<!--  transform:rotateY(180deg);-->
<!--  background:#111;-->
<!--  color:white;-->
<!--  display:flex;-->
<!--  align-items:center;-->
<!--  justify-content:center;-->
<!--  text-align:center;-->
<!--  padding:20px;-->
<!--}-->
<!--</style>-->
<template>
  <div class="card_team">
    <div class="card-inner">

      <div class="card-front">
        <img :src="member.image" alt="" />
        <div class="info">
          <h3>{{ member.name }}</h3>
          <p>{{ member.role }}</p>
        </div>
      </div>

      <div class="card-back">
        <h3>{{ member.name }}</h3>
        <p>{{ member.description }}</p>
      </div>

    </div>
  </div>
</template>

<script setup>
defineProps({
  member: Object
})
</script>

<style scoped>

.card_team{
  width:180px;
  height:260px;
  perspective:1000px;
}

/* inner card */
.card-inner{
  width:100%;
  height:100%;
  position:relative;
  transform-style:preserve-3d;
  transition: transform 0.8s;
}

/* hover flip */
.card_team:hover .card-inner{
  transform:rotateY(180deg);
}

.card-front,
.card-back{
  position:absolute;
  width:100%;
  height:100%;
  backface-visibility:hidden;
  overflow:hidden;

  clip-path: polygon(
    0 0,
    calc(100% - 25px) 0,
    100% 25px,
    100% 100%,
    25px 100%,
    0 calc(100% - 25px)
  );
}

.card-front img{
  width:100%;
  height:100%;
  object-fit:cover;
}

.info{
  position:absolute;
  bottom:10px;
  left:10px;
  color:white;
}

.card-back{
  transform:rotateY(180deg);
  background:#111;
  color:white;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
  padding:20px;
}

</style>
