<script setup>
import { Quote } from 'lucide-vue-next';

const testimonials = [
  {
    id: 1,
    name: 'Michael Chen',
    role: 'Property Developer',
    content: 'Outstanding professionalism and quality. The team delivered our commercial project on time and exceeded our expectations. Their attention to detail is remarkable.',
  },
  {
    id: 2,
    name: 'Sarah Williams',
    role: 'Homeowner',
    content: 'From consultation to completion, the experience was seamless. They transformed our vision into reality with incredible craftsmanship and transparency.',
  },
  {
    id: 3,
    name: 'David Martinez',
    role: 'Architect',
    content: 'A reliable partner for our architectural projects. Their engineering expertise and commitment to quality make them our first choice for construction services.',
  },
];
</script>

<template>
  <section class="py-5 bg-black text-white" style="padding-top: 6rem !important; padding-bottom: 6rem !important;">
    <div class="container px-4 px-md-5" style="max-width: 1280px;">
      <div class="text-center mb-5" style="margin-bottom: 4rem !important;">
        <h2 class="display-5 fw-normal mb-3 tracking-tight">Client Testimonials</h2>
        <div class="bg-white mx-auto mb-4" style="width: 6rem; height: 1px;"></div>
        <p class="text-secondary mx-auto" style="max-width: 42rem; color: #9ca3af !important;">
          What our clients say about working with us
        </p>
      </div>

      <div class="row g-4">
        <div v-for="testimonial in testimonials" :key="testimonial.id" class="col-12 col-md-4">
          <div class="p-4 p-lg-5 h-100 border testimonial-card transition-colors" style="border-color: #374151 !important;">
            <Quote :size="32" class="mb-4 text-secondary stroke-1-5" style="color: #6b7280 !important;" />
            <p class="mb-4 leading-relaxed" style="color: #d1d5db;">
              "{{ testimonial.content }}"
            </p>
            <div class="pt-3 border-top" style="border-color: #374151 !important;">
              <p class="tracking-wide mb-1 mb-0">{{ testimonial.name }}</p>
              <p class="small mb-0" style="color: #6b7280;">{{ testimonial.role }}</p>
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

.transition-colors {
  transition: border-color 0.3s ease-in-out;
}

.testimonial-card:hover {
  border-color: white !important;
}
</style>
