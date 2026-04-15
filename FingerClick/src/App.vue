<template>
  <div ref="canvasContainer" class="three-container"></div>
  <div class="content-layer">
    <header>
      <h1>Meine Portfolio-Seite</h1>
      <nav>
        <ul>
          <li>Home</li>
          <li>Über mich</li>
          <li>Kontakt</li>
        </ul>
      </nav>
    </header>

    <main>
      <section class="hero">
        <h2>Willkommen in der 3D-Welt</h2>
        <p>Diese Texte liegen über der Three.js Animation.</p>
        <button @click="handleMouseClick">Klick mich</button>
      </section>
      
      <div style="height: 2000px;"></div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';

const canvasContainer = ref(null);
let scene, camera, renderer;
let mouseCursorGroup = null; 
let centerCursorGroup = null; 

let isAnimating = false;
let animationProgress = 0; 
let animationProgress1 = 0;

const mouse = new THREE.Vector2();

const onMouseMove = (event) => {
  mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
  mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;
};

const handleMouseClick = () => {
  if (!isAnimating) {
    isAnimating = true;
    animationProgress = 0;
  }
};

onMounted(() => {
  // --- 1. Setup Scene, Camera, Renderer ---
  scene = new THREE.Scene();
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
  camera.position.z = 5;

  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(window.devicePixelRatio);
  canvasContainer.value.appendChild(renderer.domElement);

  // --- 2. Licht hinzufügen ---
  const ambientLight = new THREE.AmbientLight(0xffffff, 1.5); 
  scene.add(ambientLight);

  const directionalLight = new THREE.DirectionalLight(0xffffff, 2);
  directionalLight.position.set(5, 5, 5);
  scene.add(directionalLight);

  // --- 3. Modell laden und anpassen ---
  const loader = new GLTFLoader();
  loader.load('/Hand_new.glb', (gltf) => {
    const model = gltf.scene;

    // --- NEU: Modell auf 50% der Originalgröße skalieren ---
    model.scale.set(0.5, 0.5, 0.5);

    // FIX 1: Modell aufstellen (von liegend zu stehend)
    model.rotation.x = THREE.MathUtils.degToRad(90);
    model.rotation.z = THREE.MathUtils.degToRad(180);

    // --- NEU: Offset für die Fingerspitze ---
    // Da die Gruppe auf der Maus liegt, verschieben wir das Modell innerhalb der Gruppe.
    // X = links/rechts | Y = hoch/runter | Z = vor/zurück
    // HINWEIS: Du musst diese Werte eventuell leicht anpassen, je nachdem, wie lang
    // der Finger in Blender modelliert wurde!
    model.position.set(0.4, 5.5, 0); 

    // FIX 2: Kantigkeit entfernen und Farbe setzen
    model.traverse((child) => {
      if (child.isMesh) {
        child.geometry.computeVertexNormals();
        child.material = new THREE.MeshStandardMaterial({
          color: 0xffffff, 
          flatShading: false, 
          metalness: 0.1,
          roughness: 0.5,
        });
      }
    });

    // A) Maus-Cursor Gruppe erstellen
    mouseCursorGroup = new THREE.Group();
    mouseCursorGroup.add(model);
    scene.add(mouseCursorGroup);

    // B) Center-Cursor Gruppe erstellen (Modell klonen)
    centerCursorGroup = new THREE.Group();
    const clonedModel = model.clone();
    centerCursorGroup.add(clonedModel);
    scene.add(centerCursorGroup);
  });

  // --- 4. Event Listener ---
  window.addEventListener('mousemove', onMouseMove);
  window.addEventListener('click', handleMouseClick);

  // --- 5. Animation Loop ---
  const animate = () => {
    requestAnimationFrame(animate);

    if (mouseCursorGroup && centerCursorGroup) {
      animationProgress1 += 0.1;

      // --- Cursor in der Mitte animieren ---
      centerCursorGroup.rotation.x = THREE.MathUtils.degToRad(180);
      centerCursorGroup.rotation.y = 0;
      centerCursorGroup.position.y = 4;
      centerCursorGroup.position.z = -2;
      centerCursorGroup.rotation.z = THREE.MathUtils.degToRad(15);
      centerCursorGroup.rotation.y += 10 * THREE.MathUtils.degToRad(animationProgress1);

      // --- Maus-Cursor bewegen ---
      const vector = new THREE.Vector3(mouse.x, mouse.y, 0);
      vector.unproject(camera);
      const dir = vector.sub(camera.position).normalize();
      const distance = -camera.position.z / dir.z;
      const pos = camera.position.clone().add(dir.multiplyScalar(distance));
      
      mouseCursorGroup.position.copy(pos);
      
      mouseCursorGroup.rotation.x = THREE.MathUtils.degToRad(180); 
      mouseCursorGroup.rotation.y = THREE.MathUtils.degToRad(0);
      mouseCursorGroup.rotation.z = THREE.MathUtils.degToRad(-45);

      // Klick-Animation
      if (isAnimating) {
        animationProgress += 0.03;
        mouseCursorGroup.position.z -= animationProgress * Math.abs(Math.sin(animationProgress * Math.PI * 3));
        mouseCursorGroup.rotation.z -= 0.1 * animationProgress * Math.abs(Math.sin(animationProgress * Math.PI * 3));
        
        if (animationProgress >= 1) {
          isAnimating = false;
        }
      }
    }
    renderer.render(scene, camera);
  };
  
  animate();
});

// --- 6. Cleanup ---
onUnmounted(() => {
  window.removeEventListener('mousemove', onMouseMove);
  window.removeEventListener('click', handleMouseClick);
  if (renderer) {
    renderer.dispose();
  }
});
</script>

<style scoped>
.three-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: 1;
  pointer-events: none; 
  background: #111;
  cursor: none;
}
.content-layer {
  position: relative;
  z-index: 2; 
  color: white;
  font-family: sans-serif;
  min-height: 100vh;
}
</style>