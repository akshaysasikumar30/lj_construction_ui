<script setup>
import { ref } from 'vue';
import { Phone, Mail, MapPin, Send } from 'lucide-vue-next';
import emailjs from '@emailjs/browser';

const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
});

const isSubmitting = ref(false);

const handleSubmit = async () => {
  isSubmitting.value = true;
  
  try {
    // Please replace 'YOUR_PUBLIC_KEY' with your actual EmailJS public key.
    await emailjs.send(
      'service_sj57t1l',
      'template_cgkk8lm',
      {
        name: formData.value.name,
        email: formData.value.email,
        phone: formData.value.phone,
        message: formData.value.message,
      },
      'cJxfL3UNUIg0l4EwW' // <--- Replace this
    );

    console.log('Form submitted:', formData.value);
    alert('Thank you for your message! We will get back to you soon.');
    
    formData.value = { name: '', email: '', phone: '', message: '' };
  } catch (error) {
    console.error('FAILED...', error);
    alert('Failed to send the message. Please ensure your EmailJS public key is set correctly.');
  } finally {
    isSubmitting.value = false;
  }
};
</script>

<template>
  <section id="contact" class="py-5 bg-white" style="padding-top: 6rem !important; padding-bottom: 6rem !important;">
    <div class="container px-4 px-md-5" style="max-width: 1280px;">
      <div class="text-center mb-5" style="margin-bottom: 4rem !important;">
        <h2 class="display-5 fw-normal mb-3 tracking-tight">Get In Touch</h2>
        <div class="bg-dark mx-auto mb-4" style="width: 6rem; height: 1px;"></div>
        <p class="text-secondary mx-auto" style="max-width: 42rem;">
          Ready to start your construction project? Contact us today for a consultation
        </p>
      </div>

      <div class="row g-5">
        <!-- Contact Information -->
        <div class="col-12 col-lg-6 d-flex flex-column gap-5">
          <div>
            <h3 class="fs-3 fw-normal mb-4 tracking-tight">Contact Information</h3>
            
            <div class="d-flex flex-column gap-4">
              <div class="d-flex align-items-start gap-3">
                <Phone :size="24" class="text-dark stroke-1-5 mt-1" />
                <div>
                  <p class="tracking-wide mb-1 fw-medium">Phone</p>
                  <p class="text-secondary mb-0">+1 (555) 123-4567</p>
                </div>
              </div>

              <div class="d-flex align-items-start gap-3">
                <Mail :size="24" class="text-dark stroke-1-5 mt-1" />
                <div>
                  <p class="tracking-wide mb-1 fw-medium">Email</p>
                  <p class="text-secondary mb-0">info@construct.com</p>
                </div>
              </div>

              <div class="d-flex align-items-start gap-3">
                <MapPin :size="24" class="text-dark stroke-1-5 mt-1" />
                <div>
                  <p class="tracking-wide mb-1 fw-medium">Location</p>
                  <p class="text-secondary mb-0">
                    123 Construction Avenue<br />
                    New York, NY 10001
                  </p>
                </div>
              </div>
            </div>
          </div>

          <div class="pt-4 border-top border-light-subtle">
            <h4 class="fs-5 tracking-wide fw-normal mb-3">Office Hours</h4>
            <div class="d-flex flex-column gap-2 text-secondary">
              <p class="mb-0">Monday - Friday: 8:00 AM - 6:00 PM</p>
              <p class="mb-0">Saturday: 9:00 AM - 2:00 PM</p>
              <p class="mb-0">Sunday: Closed</p>
            </div>
          </div>
        </div>

        <!-- Contact Form -->
        <div class="col-12 col-lg-6">
          <div class="border border-light-subtle p-4 p-md-5">
            <form @submit.prevent="handleSubmit" class="d-flex flex-column gap-4">
              <div>
                <label for="name" class="form-label small tracking-wide fw-medium text-dark mb-2">
                  Full Name *
                </label>
                <input
                  type="text"
                  id="name"
                  v-model="formData.name"
                  required
                  class="form-control form-control-lg rounded-0 px-3 py-2 fs-6 border-secondary-subtle focus-ring focus-ring-dark transition-colors"
                />
              </div>

              <div>
                <label for="email" class="form-label small tracking-wide fw-medium text-dark mb-2">
                  Email Address *
                </label>
                <input
                  type="email"
                  id="email"
                  v-model="formData.email"
                  required
                  class="form-control form-control-lg rounded-0 px-3 py-2 fs-6 border-secondary-subtle focus-ring focus-ring-dark transition-colors"
                />
              </div>

              <div>
                <label for="phone" class="form-label small tracking-wide fw-medium text-dark mb-2">
                  Phone Number
                </label>
                <input
                  type="tel"
                  id="phone"
                  v-model="formData.phone"
                  class="form-control form-control-lg rounded-0 px-3 py-2 fs-6 border-secondary-subtle focus-ring focus-ring-dark transition-colors"
                />
              </div>

              <div>
                <label for="message" class="form-label small tracking-wide fw-medium text-dark mb-2">
                  Project Details *
                </label>
                <textarea
                  id="message"
                  v-model="formData.message"
                  required
                  rows="5"
                  class="form-control form-control-lg rounded-0 px-3 py-2 fs-6 border-secondary-subtle focus-ring focus-ring-dark transition-colors"
                  style="resize: none;"
                ></textarea>
              </div>

              <button
                type="submit"
                :disabled="isSubmitting"
                class="btn btn-dark w-100 py-3 d-flex align-items-center justify-content-center gap-2 rounded-0 btn-custom-hover group mt-2"
              >
                <span class="tracking-wide fw-medium">{{ isSubmitting ? 'Sending...' : 'Send Message' }}</span>
                <Send v-if="!isSubmitting" :size="20" class="send-icon transition-transform" />
              </button>
            </form>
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

.stroke-1-5 {
  stroke-width: 1.5;
}

.transition-colors {
  transition: border-color 0.2s ease-in-out, box-shadow 0.2s ease-in-out;
}

.form-control:focus {
  border-color: #212529;
  box-shadow: none;
}

/* Custom interactive styles */
.btn-custom-hover {
  transition: background-color 0.2s ease-in-out;
}
.btn-custom-hover:hover {
  background-color: #374151 !important; /* gray-800 equivalent */
}

/* Icon translation on hover */
.send-icon {
  transition: transform 0.2s ease-in-out;
}
.btn-custom-hover:hover .send-icon {
  transform: translateX(4px);
}
</style>