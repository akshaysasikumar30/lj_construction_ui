<script setup>
import { MessageSquare, Ruler, DollarSign, HardHat, CheckCircle2 } from 'lucide-vue-next';

const steps = [
  {
    number: '01',
    icon: MessageSquare,
    title: 'Consultation',
    description: 'Initial meeting to discuss your vision, requirements, and project goals.',
  },
  {
    number: '02',
    icon: Ruler,
    title: 'Planning & Design',
    description: 'Detailed architectural plans and design specifications for your project.',
  },
  {
    number: '03',
    icon: DollarSign,
    title: 'Cost Estimation',
    description: 'Comprehensive cost breakdown and budget planning for transparency.',
  },
  {
    number: '04',
    icon: HardHat,
    title: 'Construction',
    description: 'Professional execution of the project with quality craftsmanship.',
  },
  {
    number: '05',
    icon: CheckCircle2,
    title: 'Project Delivery',
    description: 'Final inspection, handover, and ongoing support for your satisfaction.',
  },
];
</script>

<template>
  <section id="process" class="py-5 bg-white" style="padding-top: 6rem !important; padding-bottom: 6rem !important;">
    <div class="container px-4 px-md-5" style="max-width: 1280px;">
      <div class="text-center mb-5" style="margin-bottom: 4rem !important;">
        <h2 class="display-5 fw-normal mb-3 tracking-tight">Our Process</h2>
        <div class="bg-dark mx-auto mb-4" style="width: 6rem; height: 1px;"></div>
        <p class="text-secondary mx-auto" style="max-width: 42rem;">
          A streamlined approach to delivering exceptional construction projects from concept to completion
        </p>
      </div>

      <div class="row g-4 position-relative">
        <div v-for="(step, index) in steps" :key="index" class="col-12 col-md-6 col-lg position-relative">
          <div class="d-flex flex-column align-items-center text-center">
            <div class="mb-4 display-1 text-light tracking-tighter lh-1 fw-bold" style="color: #e5e7eb !important;">
              {{ step.number }}
            </div>
            <component 
              :is="step.icon" 
              :size="40" 
              class="mb-4 text-dark stroke-1-5 z-1 bg-white" 
            />
            <h3 class="fs-5 mb-3 tracking-wide fw-normal">{{ step.title }}</h3>
            <p class="small text-secondary leading-relaxed">
              {{ step.description }}
            </p>
          </div>
          
          <!-- Connector Line - Hidden on last item -->
          <div 
            v-if="index < steps.length - 1" 
            class="d-none d-lg-block position-absolute w-100 bg-light-subtle" 
            style="height: 1px; top: 4.5rem; left: 50%; z-index: 0;"
          ></div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.tracking-tight {
  letter-spacing: -0.025em;
}

.tracking-tighter {
  letter-spacing: -0.05em;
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
</style>
