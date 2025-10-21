<template>
  <div id="home-page">
    <!-- Template HTML goes here -->
    <canvas id="bg"></canvas>
    <section class="content">
  <div class="text-container">
    <h1>Hello, I’m Luis</h1>
    <p>Welcome to my Three.js Vue landing page!</p>
    <router-link to="/login" class="login-btn">Go to Login</router-link>
  </div>
</section>
  </div>
</template>

<script>
import * as THREE from "three";

export default {
  name: "HomePage",
  mounted() {
    // === THREE.JS SETUP ===
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(
      75,
      window.innerWidth / window.innerHeight,
      0.1,
      1000
    );

    const renderer = new THREE.WebGLRenderer({
      canvas: document.querySelector("#bg"),
    });
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);

    // === BASIC 3D OBJECT ===
    const geometry = new THREE.TorusGeometry(10, 3, 16, 100);
    const material = new THREE.MeshStandardMaterial({ color: 0x0077ff });
    const torus = new THREE.Mesh(geometry, material);
    scene.add(torus);

    const pointLight = new THREE.PointLight(0xffffff);
    pointLight.position.set(5, 5, 5);
    scene.add(pointLight);

    camera.position.z = 30;

    function animate() {
      requestAnimationFrame(animate);
      torus.rotation.x += 0.01;
      torus.rotation.y += 0.005;
      renderer.render(scene, camera);
    }
    animate();

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  },
};
</script>

<style>
#home-page {
  margin: 0;
  padding: 0;
  overflow: hidden;
}
#bg {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
}
.content {
  position: absolute;
  top: 40%;
  left: 10%;
  color: white;
  font-family: Arial, sans-serif;
}
.content {
  position: absolute;
  top: 40%;
  left: 10%;
  transform: translateY(-40%);
  color: white;
  font-family: Arial, sans-serif;
  z-index: 5; /* 👈 ensures it's above the 3D background */
}

.text-container {
  background-color: rgba(0, 0, 0, 0.5); /* optional: add contrast */
  padding: 20px;
  border-radius: 10px;
  width: fit-content;
}

.login-btn {
  display: inline-block;
  margin-top: 20px;
  padding: 10px 20px;
  background: #0077ff;
  color: white;
  text-decoration: none;
  border-radius: 5px;
  font-weight: bold;
  transition: 0.3s;
  z-index: 10; /* 👈 keeps it clickable */
  position: relative;
}
.login-btn:hover {
  background: #005fcc;
}
</style>