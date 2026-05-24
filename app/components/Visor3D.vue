<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const contenedor3D = ref(null)

let escena, camara, renderizador, controles, animacionId, modelo

onMounted(() => {
  // 1. ESCENA
  escena = new THREE.Scene()
  escena.background = new THREE.Color(0x0b0c1a) // Más tipo espacio

  // 2. CÁMARA (más lejos para ver planeta completo)
  camara = new THREE.PerspectiveCamera(
    75,
    contenedor3D.value.clientWidth / contenedor3D.value.clientHeight,
    0.1,
    1000
  )
  camara.position.set(0, 2, 6)

  // 3. RENDER
  renderizador = new THREE.WebGLRenderer({
    antialias: true,
    alpha: false
  })
  renderizador.setSize(
    contenedor3D.value.clientWidth,
    contenedor3D.value.clientHeight
  )
  renderizador.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderizador.shadowMap.enabled = true
  contenedor3D.value.appendChild(renderizador.domElement)

  // 4. LUCES (mejor para estilo voxel)
  const ambient = new THREE.AmbientLight(0xffffff, 0.9)
  escena.add(ambient)

  const directional = new THREE.DirectionalLight(0xffffff, 1.2)
  directional.position.set(5, 5, 5)
  escena.add(directional)

  const backLight = new THREE.DirectionalLight(0x88ccff, 0.6)
  backLight.position.set(-5, 3, -5)
  escena.add(backLight)

  // 5. CARGAR MODELO (PLANETA)
  const loader = new GLTFLoader()
  loader.load(
    '/models/planet.glb',
    (gltf) => {
      modelo = gltf.scene

      // 🔥 IMPORTANTE: estos valores son clave para ESTE modelo
      modelo.scale.set(0.3, 0.3, 0.3)   // Ajusta si lo ves gigante o pequeño
      camara.position.set(0, 0, 0)
      modelo.rotation.y = Math.PI / 2

      escena.add(modelo)

      console.log('✅ Planeta cargado correctamente')
    },
    (progress) => {
      console.log(`Cargando: ${(progress.loaded / progress.total * 100).toFixed(1)}%`)
    },
    (error) => {
      console.error('❌ Error al cargar el modelo:', error)
    }
  )

  // 6. CONTROLES
  controles = new OrbitControls(camara, renderizador.domElement)
  controles.enableDamping = true
  controles.dampingFactor = 0.08
  controles.enableZoom = true
  controles.enablePan = false
  controles.minDistance = 3
  controles.maxDistance = 10

  // 7. ANIMACIÓN
  const animar = () => {
    animacionId = requestAnimationFrame(animar)

    // 🌍 Rotación automática del planeta
    if (modelo) {
      modelo.rotation.y += 0.003
    }

    controles.update()
    renderizador.render(escena, camara)
  }
  animar()

  // Resize
  const handleResize = () => {
    if (!camara || !renderizador || !contenedor3D.value) return
    camara.aspect = contenedor3D.value.clientWidth / contenedor3D.value.clientHeight
    camara.updateProjectionMatrix()
    renderizador.setSize(
      contenedor3D.value.clientWidth,
      contenedor3D.value.clientHeight
    )
  }
  window.addEventListener('resize', handleResize)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animacionId)
  if (renderizador) {
    renderizador.dispose()
    renderizador.domElement.remove()
  }
})
</script>

<template>
  <div class="contenedor-visor">
    <div ref="contenedor3D" class="canvas-3d"></div>
  </div>
</template>

<style scoped>
.contenedor-visor {
  width: 100%;
  display: flex;
  justify-content: center;
  padding: 2rem 0;
}

.canvas-3d {
  width: 900px;
  height: 600px;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 15px 35px rgba(0,0,0,0.4);
}
</style>