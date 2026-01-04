<template>
  <nav class="navbar">
    <div class="nav-container">

      <!-- LOGO -->
      <div class="logo">
        <!-- <span class="logo-cloud">☁</span> -->
        <h2>PayaNet</h2>
      </div>

      <!-- DESKTOP MENU -->
      <ul class="nav-links" :class="{ open: menuOpen }">
        <li><a href="#home" @click="closeMenu">Home</a></li>
        <li><a href="#about" @click="closeMenu">About</a></li>
        <li><a href="#vps" @click="closeMenu">VPS</a></li>
        <li><a href="#contact" @click="closeMenu">Contact</a></li>
      </ul>

      <!-- HAMBURGER -->
      <div class="hamburger" @click="menuOpen = !menuOpen">
        <span></span>
        <span></span>
        <span></span>
      </div>

    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const closeMenu = () => {
  menuOpen.value = false
}
</script>

<style scoped>
/* ===== NAVBAR BASE ===== */
.navbar {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 1000;
  background: rgba(11, 18, 32, 0.75);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid rgba(255,255,255,.05);
}

.nav-container {
  max-width: 1200px;
  margin: auto;
  padding: 10px 16px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* ===== LOGO ===== */
.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-cloud {
  font-size: 22px;
}

.logo h2 {
  font-size: 30px;
  font-weight: 700;
  color: var(--text-main);
}

/* ===== LINKS ===== */
.nav-links {
  list-style: none;
  display: flex;
  gap: 32px;
}

.nav-links a {
  text-decoration: none;
  color: var(--text-main);
  font-weight: 500;
  font-size: 15px;
  position: relative;
  transition: 0.3s ease;
}

.nav-links a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -6px;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, #3b82f6, #38bdf8);
  transition: 0.3s ease;
}

.nav-links a:hover::after {
  width: 100%;
}

/* ===== HAMBURGER ===== */
.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  cursor: pointer;
}

.hamburger span {
  width: 24px;
  height: 2px;
  background: var(--text-main);
  border-radius: 4px;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 768px) {

  .hamburger {
    display: flex;
  }

  .nav-links {
    position: absolute;
    top: 70px;
    right: 16px;
    background: rgba(11, 18, 32, 0.95);
    backdrop-filter: blur(14px);
    flex-direction: column;
    gap: 18px;
    padding: 20px;
    border-radius: 18px;
    width: 200px;
    display: none;
  }

  .nav-links.open {
    display: flex;
  }

  .nav-links a {
    font-size: 16px;
  }
}
</style>
