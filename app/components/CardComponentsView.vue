<!--<template>-->
<!--  <div ref="map" class="map"></div>-->
<!--</template>-->

<!--<script setup>-->
<!--import { onMounted, ref } from "vue"-->

<!--const map = ref(null)-->

<!--onMounted(async () => {-->

<!--  const jsVectorMap = (await import("jsvectormap")).default-->
<!--  await import("jsvectormap/dist/maps/world.js")-->

<!--  const mapInstance = new jsVectorMap({-->
<!--    selector: map.value,-->
<!--    map: "world",-->

<!--    zoomButtons: false,-->

<!--    regionStyle: {-->
<!--      initial: {-->
<!--        fill: "#2c2c3c"-->
<!--      },-->
<!--      hover: {-->
<!--        fill: "#00eaff"-->
<!--      },-->
<!--      selected: {-->
<!--        fill: "#00eaff"-->
<!--      }-->
<!--    },-->

<!--    // Hover tooltip-->
<!--    onRegionTooltipShow(event, tooltip, code) {-->
<!--      tooltip.text(tooltip.text())-->
<!--    },-->

<!--    // ⭐ Click bo‘lganda belgilanadi-->
<!--    onRegionClick(event, code) {-->
<!--      mapInstance.setSelectedRegions(code)-->
<!--    }-->

<!--  })-->

<!--})-->
<!--</script>-->

<!--<style scoped>-->
<!--.map{-->
<!--  margin-top: 140px;-->
<!--  width:100%;-->
<!--  height:500px;-->
<!--  background:#1b0a1e;-->
<!--}-->
<!--</style>-->
<!--<template>-->
<!--  <div ref="map" class="map"></div>-->
<!--</template>-->

<!--<script setup>-->
<!--import { onMounted, ref } from "vue"-->

<!--const map = ref(null)-->

<!--onMounted(async () => {-->

<!--  const jsVectorMap = (await import("jsvectormap")).default-->
<!--  await import("jsvectormap/dist/maps/world.js")-->

<!--  new jsVectorMap({-->
<!--    selector: map.value,-->
<!--    map: "world",-->

<!--    zoomButtons: false,-->

<!--    regionStyle: {-->
<!--      initial: { fill: "#2c2c3c" },-->
<!--      hover: { fill: "#00eaff" },-->
<!--      selected: { fill: "#00eaff" }-->
<!--    },-->

<!--    // mamlakat nomlarini ustiga chiqarish-->
<!--    labels: {-->
<!--      regions: {-->
<!--        render(code) {-->
<!--          return code   // davlat kodi chiqadi (UZ, RU, US)-->
<!--        }-->
<!--      }-->
<!--    },-->

<!--    onRegionClick(event, code) {-->
<!--      this.setSelectedRegions(code)-->
<!--    }-->

<!--  })-->

<!--})-->
<!--</script>-->

<!--<style scoped>-->
<!--.map{-->
<!--  margin-top:140px;-->
<!--  width:100%;-->
<!--  height:500px;-->
<!--  background:#1b0a1e;-->
<!--}-->
<!--</style>-->
<template>
  <div ref="map" class="map"></div>
</template>

<script setup>
import { onMounted, ref } from "vue"

const map = ref(null)
const selectedRegions = ref([])

onMounted(async () => {

  const jsVectorMap = (await import("jsvectormap")).default
  await import("jsvectormap/dist/maps/world.js")

  const mapInstance = new jsVectorMap({
    selector: map.value,
    map: "world",

    zoomButtons: false,

    regionStyle: {
      initial: {
        fill: "#2c2c3c"
      },
      hover: {
        fill: "#00eaff"
      },
      selected: {
        fill: "#00eaff"
      }
    },
    labels: {
        regions: {
            render(code) {
              return code   // davlat kodi chiqadi (UZ, RU, US)
            }
        }
    },
    // ⭐ hover bo‘lganda mamlakat nomi chiqadi
    onRegionTooltipShow(event, tooltip, code) {
      const name = mapInstance.regions[code].config.name
      tooltip.text(name)
    },

    onRegionClick(event, code) {

      if (selectedRegions.value.includes(code)) {
        selectedRegions.value = selectedRegions.value.filter(r => r !== code)
      } else {
        selectedRegions.value.push(code)
      }

      mapInstance.setSelectedRegions(selectedRegions.value)
    }

  })

})
</script>

<style scoped>
.map{
  margin-top:140px;
  width:100%;
  height:500px;
}
</style>
