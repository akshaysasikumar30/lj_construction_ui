<script setup>
import { Award, Users, Target } from 'lucide-vue-next';
</script>

<template>
  <section id="about" class="py-5 bg-light" style="padding-top: 6rem !important; padding-bottom: 6rem !important;">
    <div class="container px-4 px-md-5" style="max-width: 1280px;">
      <div class="row align-items-center gy-5">
        <!-- Image -->
        <div class="col-12 col-lg-6">
          <div class="position-relative">
            <div class="position-relative w-100 placeholder-aspect">
              <img
                src="https://images.unsplash.com/photo-1760009436767-d154e930e55c?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxwcm9mZXNzaW9uYWwlMjBjb25zdHJ1Y3Rpb24lMjB0ZWFtJTIwd29ya2Vyc3xlbnwxfHx8fDE3NzM0OTQ3OTF8MA&ixlib=rb-4.1.0&q=80&w=1080&utm_source=figma&utm_medium=referral"
                alt="Construction team"
                class="w-100 h-100 object-fit-cover filter-grayscale position-absolute top-0 start-0 z-1"
              />
              <div class="position-absolute top-0 start-0 w-100 h-100 border border-4 border-dark translate-offset z-0"></div>
            </div>
          </div>
        </div>

        <!-- Content -->
        <div class="col-12 col-lg-6 ps-lg-5">
          <h2 class="display-5 fw-normal mb-4 tracking-tight">About Us</h2>
          <div class="bg-dark mb-4" style="width: 6rem; height: 1px;"></div>
          
          <p class="fs-5 text-secondary mb-4 leading-relaxed">
            With over two decades of experience in the construction industry, we have built 
            a reputation for delivering exceptional quality, reliability, and professionalism 
            in every project we undertake.
          </p>
          
          <p class="text-secondary mb-5 leading-relaxed">
            Our team of skilled engineers, architects, and construction professionals is 
            committed to bringing your vision to life. We combine traditional craftsmanship 
            with modern technology to ensure every project meets the highest standards of 
            excellence.
          </p>

          <div class="row g-4">
            <div class="col-12 col-sm-4 text-center text-sm-start">
              <Award :size="32" class="mb-3 text-dark stroke-1-5 mx-auto mx-sm-0 d-block" />
              <h3 class="fs-3 fw-normal mb-1">20+</h3>
              <p class="small text-secondary tracking-wide mb-0">Years Experience</p>
            </div>
            <div class="col-12 col-sm-4 text-center text-sm-start">
              <Users :size="32" class="mb-3 text-dark stroke-1-5 mx-auto mx-sm-0 d-block" />
              <h3 class="fs-3 fw-normal mb-1">500+</h3>
              <p class="small text-secondary tracking-wide mb-0">Projects Completed</p>
            </div>
            <div class="col-12 col-sm-4 text-center text-sm-start">
              <Target :size="32" class="mb-3 text-dark stroke-1-5 mx-auto mx-sm-0 d-block" />
              <h3 class="fs-3 fw-normal mb-1">100%</h3>
              <p class="small text-secondary tracking-wide mb-0">Client Satisfaction</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.tracking-tight {
  letter-spacing: -0.025em;
}

.tracking-wide {
  letter-spacing: 0.025em;
}

.leading-relaxed {
  line-height: 1.625;
}

.stroke-1-5 {
  stroke-width: 1.5;
}

.filter-grayscale {
  filter: grayscale(100%);
}

.object-fit-cover {
  object-fit: cover;
}

/* Aspect ratio 4/3 placeholder */
.placeholder-aspect {
  padding-bottom: 75%; /* (3/4) * 100 */
}

.translate-offset {
  transform: translate(1rem, 1rem); /* translate-x-4 translate-y-4 equivalent */
}
</style>
