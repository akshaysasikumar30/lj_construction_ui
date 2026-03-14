<script setup>
import { ref } from 'vue';
import { ExternalLink } from 'lucide-vue-next';

const projects = [
  {
    id: 1,
    title: 'Modern Residential Complex',
    category: 'Residential',
    image: 'https://images.unsplash.com/photo-1772381618118-78345392aeb9?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxtb2Rlcm4lMjByZXNpZGVudGlhbCUyMGNvbnN0cnVjdGlvbiUyMGhvdXNlfGVufDF8fHx8MTc3MzUwMDY4OXww&ixlib=rb-4.1.0&q=80&w=1080&utm_source=figma&utm_medium=referral',
  },
  {
    id: 2,
    title: 'Commercial Steel Structure',
    category: 'Commercial',
    image: 'https://images.unsplash.com/photo-1621831337120-95dfd510b4f8?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxjb21tZXJjaWFsJTIwYnVpbGRpbmclMjBjb25zdHJ1Y3Rpb24lMjBzdGVlbHxlbnwxfHx8fDE3NzM1MDA2ODl8MA&ixlib=rb-4.1.0&q=80&w=1080&utm_source=figma&utm_medium=referral',
  },
  {
    id: 3,
    title: 'Luxury Home Construction',
    category: 'Residential',
    image: 'https://images.unsplash.com/photo-1771366260867-7e07094579d7?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxsdXh1cnklMjBob21lJTIwY29uc3RydWN0aW9uJTIwZXh0ZXJpb3J8ZW58MXx8fHwxNzczNTAwNjkwfDA&ixlib=rb-4.1.0&q=80&w=1080&utm_source=figma&utm_medium=referral',
  },
  {
    id: 4,
    title: 'Concrete Architecture',
    category: 'Commercial',
    image: 'https://images.unsplash.com/photo-1638376007478-83141a1eddd1?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxtb2Rlcm4lMjBhcmNoaXRlY3R1cmUlMjBjb25jcmV0ZSUyMHN0cnVjdHVyZXxlbnwxfHx8fDE3NzM1MDA2OTB8MA&ixlib=rb-4.1.0&q=80&w=1080&utm_source=figma&utm_medium=referral',
  },
  {
    id: 5,
    title: 'Engineering & Planning',
    category: 'Planning',
    image: 'https://images.unsplash.com/photo-1765378025255-5c2ff04563f4?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxlbmdpbmVlcmluZyUyMGNvbnN0cnVjdGlvbiUyMGJsdWVwcmludCUyMHBsYW5zfGVufDF8fHx8MTc3MzUwMDY5MXww&ixlib=rb-4.1.0&q=80&w=1080&utm_source=figma&utm_medium=referral',
  },
  {
    id: 6,
    title: 'Construction Site Development',
    category: 'Commercial',
    image: 'https://images.unsplash.com/photo-1763665814710-b0067b823603?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxjb25zdHJ1Y3Rpb24lMjB3b3JrZXJzJTIwYnVpbGRpbmclMjBwcm9qZWN0fGVufDF8fHx8MTc3MzUwMDY4OHww&ixlib=rb-4.1.0&q=80&w=1080&utm_source=figma&utm_medium=referral',
  },
];

const hoveredId = ref(null);
</script>

<template>
  <section id="portfolio" class="py-5 bg-light" style="padding-top: 6rem !important; padding-bottom: 6rem !important;">
    <div class="container px-4 px-md-5" style="max-width: 1280px;">
      <div class="text-center mb-5" style="margin-bottom: 4rem !important;">
        <h2 class="display-5 fw-normal mb-3 tracking-tight">Our Portfolio</h2>
        <div class="bg-dark mx-auto mb-4" style="width: 6rem; height: 1px;"></div>
        <p class="text-secondary mx-auto" style="max-width: 42rem;">
          Explore our completed projects showcasing quality craftsmanship and attention to detail
        </p>
      </div>

      <div class="row g-4">
        <div v-for="project in projects" :key="project.id" class="col-12 col-md-6 col-lg-4">
          <div
            class="position-relative overflow-hidden bg-dark placeholder-aspect cursor-pointer project-card"
            @mouseenter="hoveredId = project.id"
            @mouseleave="hoveredId = null"
          >
            <img
              :src="project.image"
              :alt="project.title"
              class="position-absolute top-0 start-0 w-100 h-100 object-fit-cover  transition-transform"
              :class="{ 'scale-110': hoveredId === project.id }"
            />
            
            <!-- Overlay -->
            <div 
              class="position-absolute inset-0 bg-black transition-opacity d-flex flex-column align-items-center justify-content-center p-4 text-white"
              :class="hoveredId === project.id ? 'opacity-80' : 'opacity-0'"
              style="z-index: 2;"
            >
              <span class="small tracking-widest text-uppercase mb-2 text-light" style="opacity: 0.8;">{{ project.category }}</span>
              <h3 class="fs-4 mb-4 text-center fw-normal">{{ project.title }}</h3>
              <ExternalLink :size="24" class="stroke-1-5" />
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

.tracking-widest {
  letter-spacing: 0.1em;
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

.cursor-pointer {
  cursor: pointer;
}

/* Aspect ratio 4/3 placeholder */
.placeholder-aspect {
  padding-bottom: 75%; /* (3/4) * 100 */
}

.inset-0 {
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
}

/* Hover transitions */
.transition-transform {
  transition: transform 0.5s ease-in-out;
}

.transition-opacity {
  transition: opacity 0.3s ease-in-out;
}

.scale-110 {
  transform: scale(1.1);
}

.opacity-0 {
  opacity: 0;
}

.opacity-80 {
  opacity: 0.80;
}
</style>
