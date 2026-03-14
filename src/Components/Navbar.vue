<script setup>
import { ref } from 'vue';

const isOpen = ref(false);

const scrollToSection = (id) => {
  const element = document.getElementById(id);
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
    isOpen.value = false;
  }
};
</script>

<template>
  <nav class="navbar navbar-light fixed-top navbar-expand-md bg-white border-bottom py-3 z-3">
    <div class="container">
      <!-- Logo + Name -->
      <a class="navbar-brand d-flex align-items-center gap-2" href="#" @click.prevent="scrollToSection('hero')">
        <span class="fs-4 text-dark fw-bold m-0" style="letter-spacing: -0.025em;">LJ CONSTRUCTIONS</span>
      </a>

      <!-- Toggler for mobile -->
      <button
        class="navbar-toggler border-0 shadow-none px-0"
        type="button"
        @click="isOpen = !isOpen"
        aria-controls="navbarNav"
        :aria-expanded="isOpen"
        aria-label="Toggle navigation"
      >
        <span class="navbar-toggler-icon"></span>
      </button>

      <!-- Navbar links -->
      <div class="collapse navbar-collapse" :class="{ show: isOpen }" id="navbarNav">
        <ul class="navbar-nav ms-auto align-items-center gap-3 gap-md-4 mt-3 mt-md-0">
          <li class="nav-item w-100 text-center text-md-start">
            <button class="btn btn-link nav-link text-dark text-uppercase fw-medium w-100" @click="scrollToSection('hero')">HOME</button>
          </li>
          <li class="nav-item w-100 text-center text-md-start">
            <button class="btn btn-link nav-link text-dark text-uppercase fw-medium w-100" @click="scrollToSection('services')">SERVICES</button>
          </li>
          <li class="nav-item w-100 text-center text-md-start">
            <button class="btn btn-link nav-link text-dark text-uppercase fw-medium w-100" @click="scrollToSection('about')">ABOUT</button>
          </li>
          <li class="nav-item w-100 text-center text-md-start">
            <button class="btn btn-link nav-link text-dark text-uppercase fw-medium w-100" @click="scrollToSection('process')">PROCESS</button>
          </li>
          <li class="nav-item w-100 text-center text-md-start">
            <button class="btn btn-link nav-link text-dark text-uppercase fw-medium w-100" @click="scrollToSection('portfolio')">PORTFOLIO</button>
          </li>
          <li class="nav-item w-100 text-center text-md-start">
            <button class="btn btn-link nav-link text-dark text-uppercase fw-medium w-100" @click="scrollToSection('contact')">CONTACT</button>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<style scoped>
.navbar-nav .nav-link {
  transition: color 0.3s ease-in-out;
  font-size: 0.875rem;
  letter-spacing: 0.05em;
  text-decoration: none;
}

.navbar-nav .nav-link:hover {
  color: #6c757d !important;
}

@media (max-width: 767px) {
  .navbar-collapse {
    background-color: white;
    padding: 1rem 0;
    border-top: 1px solid #dee2e6;
    margin-top: 0.5rem;
  }
}
</style>
