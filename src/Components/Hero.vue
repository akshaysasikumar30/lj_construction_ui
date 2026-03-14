<script setup>
import { ArrowRight } from 'lucide-vue-next';

const scrollToSection = (id) => {
  const element = document.getElementById(id);
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
  }
};
</script>

<template>
  <section id="hero" class="position-relative vh-100 d-flex align-items-center justify-content-center">
    <!-- Background Image with Overlay -->
    <div class="position-absolute top-0 start-0 w-100 h-100">
      <img
        src="/Assets/jimmy-chang-ACt8ycSzpdE-unsplash.jpg"
        alt="Construction site"
        class="w-100 h-100 object-fit-cover"
      />
      <div class="position-absolute top-0 start-0 w-100 h-100 bg-black opacity-50"></div>
    </div>

    <!-- Content -->
    <div class="position-relative z-1 container px-4 px-md-5 text-center" style="max-width: 1024px;">
      <h1 class="display-3 display-md-1 mb-4 text-white fw-bold tracking-tight">
        Building Your Vision<br />Into Reality
      </h1>
      <p class="fs-5 fs-md-4 text-white-50 mb-5 mx-auto" style="max-width: 672px;">
        Professional construction and engineering services delivering excellence, 
        quality, and reliability for over 20 years
      </p>
      <div class="d-flex flex-column flex-sm-row gap-3 justify-content-center">
        <button 
          @click="scrollToSection('contact')"
          class="btn btn-light px-5 py-3 d-flex align-items-center justify-content-center gap-2 rounded-0 btn-custom-hover group"
        >
          <span class="tracking-wide fw-medium">Get an Estimate</span>
          <ArrowRight :size="20" class="arrow-icon transition-transform" />
        </button>
        <button 
          @click="scrollToSection('services')"
          class="btn btn-outline-light px-5 py-3 rounded-0 btn-custom-outline-hover"
        >
          <span class="tracking-wide fw-medium">View Our Services</span>
        </button>
      </div>
    </div>
  </section>
</template>

<style scoped>

.object-fit-cover {
  object-fit: cover;
}

.tracking-tight {
  letter-spacing: -0.025em;
}

.tracking-wide {
  letter-spacing: 0.025em;
}

/* Custom interactive styles */
.btn-custom-hover {
  transition: background-color 0.2s ease-in-out;
}
.btn-custom-hover:hover {
  background-color: #f3f4f6 !important; /* gray-100 equivalent */
}

/* Icon translation on hover */
.arrow-icon {
  transition: transform 0.2s ease-in-out;
}
.btn-custom-hover:hover .arrow-icon {
  transform: translateX(4px);
}

.btn-custom-outline-hover {
  border-width: 2px !important;
  transition: all 0.2s ease-in-out;
}
.btn-custom-outline-hover:hover {
  background-color: white !important;
  color: black !important;
}
</style>
