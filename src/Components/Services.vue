<script setup>
import { Building2, Home, Calculator, Wrench, ClipboardList } from 'lucide-vue-next';

const services = [
  {
    icon: Building2,
    title: 'Construction',
    description: 'Complete construction services for residential and commercial projects with expert craftsmanship.',
  },
  {
    icon: Home,
    title: 'Architectural Design',
    description: 'Custom house plans and architectural designs tailored to your vision and requirements.',
  },
  {
    icon: Calculator,
    title: 'Cost Estimation',
    description: 'Accurate and detailed cost estimates to help you plan and budget your construction project.',
  },
  {
    icon: Wrench,
    title: 'Renovation',
    description: 'Transform and upgrade existing spaces with our professional renovation and remodeling services.',
  },
  {
    icon: ClipboardList,
    title: 'Project Consultation',
    description: 'Expert guidance and consultation throughout every phase of your construction project.',
  },
];
</script>

<template>
  <section id="services" class="py-5 bg-white" style="padding-top: 6rem !important; padding-bottom: 6rem !important;">
    <div class="container px-4 px-md-5" style="max-width: 1280px;">
      <div class="text-center mb-5" style="margin-bottom: 4rem !important;">
        <h2 class="display-5 fw-normal mb-3 tracking-tight">Our Services</h2>
        <div class="bg-dark mx-auto" style="width: 6rem; height: 1px;"></div>
      </div>

      <div class="row g-4">
        <div v-for="(service, index) in services" :key="index" class="col-12 col-md-6 col-lg-4">
          <div class="p-5 border border-light-subtle h-100 transition-all duration-300 service-card-hover group">
            <component 
              :is="service.icon" 
              :size="48" 
              class="mb-4 text-dark stroke-1-5"
            />
            <h3 class="fs-4 mb-3 tracking-wide fw-normal">{{ service.title }}</h3>
            <p class="text-secondary leading-relaxed mb-0">
              {{ service.description }}
            </p>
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

/* Custom hover effects for service cards */
.transition-all {
  transition: all 0.3s ease-in-out;
}

.service-card-hover:hover {
  border-color: #212529 !important; /* Bootstrap dark color */
}
</style>
