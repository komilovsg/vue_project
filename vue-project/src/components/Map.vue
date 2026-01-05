<template>
  <div ref="mapContainer" class="w-full h-96 rounded-xl overflow-hidden"></div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

// Fix for default marker icon in Vite
import icon from 'leaflet/dist/images/marker-icon.png'
import iconShadow from 'leaflet/dist/images/marker-shadow.png'

const mapContainer = ref<HTMLElement | null>(null)
let map: L.Map | null = null

// Координаты Душанбе
const dushanbeCoords: [number, number] = [38.5598, 68.7870]

onMounted(() => {
  if (!mapContainer.value) return

  // Fix default icon
  const DefaultIcon = L.icon({
    iconUrl: icon,
    shadowUrl: iconShadow,
    iconSize: [25, 41],
    iconAnchor: [12, 41],
    popupAnchor: [1, -34],
    shadowSize: [41, 41],
  })
  L.Marker.prototype.options.icon = DefaultIcon

  // Инициализация карты
  map = L.map(mapContainer.value).setView(dushanbeCoords, 13)

  // Добавление черно-белых тайлов Stamen Toner (белые улицы на черном фоне)
  L.tileLayer('https://stamen-tiles-{s}.a.ssl.fastly.net/toner/{z}/{x}/{y}{r}.png', {
    attribution:
      'Map tiles by <a href="http://stamen.com">Stamen Design</a>, <a href="http://creativecommons.org/licenses/by/3.0">CC BY 3.0</a> &mdash; Map data &copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
    subdomains: 'abcd',
    maxZoom: 20,
  }).addTo(map)

  // Добавление маркера
  L.marker(dushanbeCoords)
    .addTo(map)
    .bindPopup('Душанбе, Таджикистан<br>Мое местоположение')
    .openPopup()
})

onUnmounted(() => {
  if (map) {
    map.remove()
    map = null
  }
})
</script>

<style>
.leaflet-container {
  background: #000000;
  filter: contrast(1.2) brightness(0.9);
}

.leaflet-popup-content-wrapper {
  background: rgba(17, 24, 39, 0.98);
  color: #f3f4f6;
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.5);
}

.leaflet-popup-tip {
  background: rgba(17, 24, 39, 0.98);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.leaflet-popup-content {
  color: #f3f4f6;
  margin: 12px;
}

.leaflet-control-zoom a {
  background-color: rgba(17, 24, 39, 0.95);
  color: #f3f4f6;
  border: 1px solid rgba(255, 255, 255, 0.15);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.leaflet-control-zoom a:hover {
  background-color: rgba(31, 41, 55, 0.95);
  border-color: rgba(255, 255, 255, 0.25);
}

.leaflet-control-attribution {
  background-color: rgba(17, 24, 39, 0.8) !important;
  color: #9ca3af !important;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.leaflet-control-attribution a {
  color: #60a5fa !important;
}
</style>

