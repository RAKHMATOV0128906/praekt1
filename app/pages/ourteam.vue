
<template>
  <NavbarComponentsView></NavbarComponentsView>
  <div class="our-team-wrapper">

    <div class="team-bg"></div>

    <div class="our-team-card">
      <div class="container">

        <div class="animation_Abaut">
          <div class="typing">Our team</div>
        </div>

        <section class="team-section">

          <div class="tabs">
            <button :class="{active: active==='leaders'}" @click="active='leaders'">
              Leadership
            </button>

            <button :class="{active: active==='employees'}" @click="active='employees'">
              Employees
            </button>
          </div>

          <div class="grid">

            <div class="department-title">Sales department</div>

            <OurTeamComponents
              v-for="leader in leaders"
              :key="leader.name"
              :member="leader"
            />

            <div v-if="active==='employees'" class="department-title">
              Design team
            </div>

            <OurTeamComponents
              v-if="active==='employees'"
              v-for="employee in employees"
              :key="employee.name"
              :member="employee"
            />

          </div>

        </section>

      </div>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'
import teamImg from '@/assets/Image/out_team/Subtract.svg'

const active = ref('leaders')

// 6 ta leadership
const leaders = [
  { name: "John Doe", role: "Director", image: teamImg, description: "Company director" },
  { name: "Alice Smith", role: "Manager", image: teamImg, description: "Operations manager" },
  { name: "Robert Brown", role: "CTO", image: teamImg, description: "Tech lead" },
  { name: "Linda White", role: "CFO", image: teamImg, description: "Finance lead" },
  { name: "Michael Green", role: "COO", image: teamImg, description: "Operations head" },
  { name: "Emma Black", role: "CMO", image: teamImg, description: "Marketing head" }
]

// 6 ta employees
const employees = [
  { name: "Brooklyn Simmons", role: "Developer", image: teamImg, description: "Frontend developer" },
  { name: "Jane Doe", role: "Designer", image: teamImg, description: "UI/UX Designer" },
  { name: "Mark Johnson", role: "QA Engineer", image: teamImg, description: "Quality assurance" },
  { name: "Sara Lee", role: "Backend Developer", image: teamImg, description: "API & Database" },
  { name: "Tom Hardy", role: "DevOps", image: teamImg, description: "Deployment & Cloud" },
  { name: "Lucy Brown", role: "Intern", image: teamImg, description: "Junior Developer" }
]
</script>

<style scoped>
.our-team-wrapper{
  position: relative;
}

/* background layer */
.team-bg{
  position: fixed;
  bottom:0;
  left:0;
  width:100%;
  height:500px;

  background-image:url("../assets/Image/baground_ourteam.svg");
  background-repeat:no-repeat;
  background-position:center bottom;
  background-size:100%;

  z-index:-1;
}

.our-team-card{
  position: relative;
}

.team-section {
  padding: 40px 20px;
}

.tabs {
  display: flex;
  gap: 5px;
  margin-bottom: 40px;
}

.tabs button {
  cursor: pointer;
  background: transparent;
  transition: 2s;
  font-weight: 500;
}

.tabs button.active,
.tabs button:hover {
  background: #111;
  color: #fff;
}

.grid{
  display:grid;
  grid-template-columns:repeat(6,1fr);
  gap:10px;
  //justify-items:center;
}

@media (max-width:1200px){
  .grid{
    grid-template-columns:repeat(4,1fr);
  }
}

@media (max-width:768px){
  .grid{
    grid-template-columns:repeat(2,1fr);
  }
}
.department-title{
  grid-column:1 / -1;
  color: white;
  font-size:18px;
  font-weight:600;
  //margin:20px 0 10px;
}
</style>
