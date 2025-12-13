<script setup>
definePageMeta({
  layout: "default",
});

const services = [
  {
    title: "Study Abroad",
    description: "Expert guidance for admissions to top universities in USA, UK, Canada, Australia, and Europe.",
    icon: "mdi:school-outline"
  },
  {
    title: "Scholarships",
    description: "Comprehensive support to find and apply for scholarships that match your profile and goals.",
    icon: "mdi:medal-outline"
  },
  {
    title: "Visa Support",
    description: "End-to-end visa application assistance with high success rates and interview preparation.",
    icon: "mdi:passport"
  }
];

const destinations = [
  { country: "USA", flag: "🇺🇸", universities: "500+ Partner Universities" },
  { country: "United Kingdom", flag: "🇬🇧", universities: "200+ Partner Universities" },
  { country: "Canada", flag: "🇨🇦", universities: "150+ Partner Universities" },
  { country: "Australia", flag: "🇦🇺", universities: "100+ Partner Universities" },
  { country: "Germany", flag: "🇩🇪", universities: "80+ Partner Universities" },
  { country: "Malaysia", flag: "🇲🇾", universities: "50+ Partner Universities" }
];

const reasons = [
  {
    title: "10+ Years Experience",
    description: "Over a decade of successfully helping Bangladeshi students achieve their dreams.",
    icon: "mdi:trophy-outline"
  },
  {
    title: "5000+ Success Stories",
    description: "Thousands of students now studying at prestigious universities worldwide.",
    icon: "mdi:account-group-outline"
  },
  {
    title: "Personalized Guidance",
    description: "One-on-one counseling tailored to your academic goals and financial situation.",
    icon: "mdi:account-heart-outline"
  },
  {
    title: "End-to-End Support",
    description: "From university selection to visa approval, we're with you every step.",
    icon: "mdi:hand-heart-outline"
  }
];
</script>

<template>
  <div>
    <!-- Hero Section -->
    <section class="py-16 md:py-24 bg-gradient-to-br from-blue-50 to-white">
      <Container>
        <div class="text-center max-w-3xl mx-auto">
          <h1 class="text-4xl md:text-5xl font-bold text-zinc-900 mb-6">
            Your Gateway to <span class="text-blue-600">World-Class Education</span>
          </h1>
          <p class="text-lg md:text-xl text-zinc-600 mb-8">
            Rufaida Global Education helps Bangladeshi students achieve their dreams of studying abroad.
            Expert guidance, proven results, and personalized support at every step.
          </p>
          <a
            href="#contact"
            class="inline-block px-8 py-4 bg-blue-600 text-white font-semibold rounded-lg hover:bg-blue-700 transition-colors"
          >
            Book Free Counseling
          </a>
        </div>
      </Container>
    </section>

    <!-- Services Section -->
    <section class="py-16 md:py-20">
      <Container>
        <div class="text-center mb-12">
          <h2 class="text-3xl md:text-4xl font-bold text-zinc-900 mb-4">Our Services</h2>
          <p class="text-zinc-600 max-w-2xl mx-auto">
            Comprehensive support for your international education journey
          </p>
        </div>
        <div class="grid md:grid-cols-3 gap-8">
          <div
            v-for="service in services"
            :key="service.title"
            class="p-6 bg-white border border-zinc-200 rounded-xl hover:shadow-lg transition-shadow"
          >
            <div class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center mb-4">
              <Icon :name="service.icon" class="text-2xl text-blue-600" />
            </div>
            <h3 class="text-xl font-semibold text-zinc-900 mb-2">{{ service.title }}</h3>
            <p class="text-zinc-600">{{ service.description }}</p>
          </div>
        </div>
      </Container>
    </section>

    <!-- Popular Destinations Section -->
    <section class="py-16 md:py-20 bg-zinc-50">
      <Container>
        <div class="text-center mb-12">
          <h2 class="text-3xl md:text-4xl font-bold text-zinc-900 mb-4">Popular Destinations</h2>
          <p class="text-zinc-600 max-w-2xl mx-auto">
            Study at top universities in these sought-after countries
          </p>
        </div>
        <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
          <div
            v-for="dest in destinations"
            :key="dest.country"
            class="p-5 bg-white border border-zinc-200 rounded-xl text-center hover:border-blue-300 transition-colors"
          >
            <span class="text-4xl mb-3 block">{{ dest.flag }}</span>
            <h3 class="text-lg font-semibold text-zinc-900 mb-1">{{ dest.country }}</h3>
            <p class="text-sm text-zinc-500">{{ dest.universities }}</p>
          </div>
        </div>
      </Container>
    </section>

    <!-- Why Choose Us Section -->
    <section class="py-16 md:py-20">
      <Container>
        <div class="text-center mb-12">
          <h2 class="text-3xl md:text-4xl font-bold text-zinc-900 mb-4">Why Choose Us</h2>
          <p class="text-zinc-600 max-w-2xl mx-auto">
            Trusted by thousands of students across Bangladesh
          </p>
        </div>
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="reason in reasons"
            :key="reason.title"
            class="text-center p-6"
          >
            <div class="w-14 h-14 bg-blue-600 rounded-full flex items-center justify-center mx-auto mb-4">
              <Icon :name="reason.icon" class="text-2xl text-white" />
            </div>
            <h3 class="text-lg font-semibold text-zinc-900 mb-2">{{ reason.title }}</h3>
            <p class="text-sm text-zinc-600">{{ reason.description }}</p>
          </div>
        </div>
      </Container>
    </section>

    <!-- Footer with Contact Info -->
    <section id="contact" class="py-16 md:py-20 bg-zinc-900 text-white">
      <Container>
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-10">
          <!-- Brand -->
          <div class="lg:col-span-2">
            <h3 class="text-2xl font-bold mb-4">Rufaida Global Education</h3>
            <p class="text-zinc-400 mb-6 max-w-md">
              Empowering Bangladeshi students to achieve their international education dreams since 2014.
            </p>
            <a
              href="#contact"
              class="inline-block px-6 py-3 bg-blue-600 text-white font-semibold rounded-lg hover:bg-blue-700 transition-colors"
            >
              Book Free Counseling
            </a>
          </div>

          <!-- Contact Info -->
          <div>
            <h4 class="text-lg font-semibold mb-4">Contact Us</h4>
            <ul class="space-y-3 text-zinc-400">
              <li class="flex items-start gap-2">
                <Icon name="mdi:map-marker-outline" class="text-lg mt-1 shrink-0" />
                <span>House 12, Road 5, Dhanmondi, Dhaka 1205, Bangladesh</span>
              </li>
              <li class="flex items-center gap-2">
                <Icon name="mdi:phone-outline" class="text-lg shrink-0" />
                <span>+880 1712-345678</span>
              </li>
              <li class="flex items-center gap-2">
                <Icon name="mdi:email-outline" class="text-lg shrink-0" />
                <span>info@rufaidaglobal.com</span>
              </li>
            </ul>
          </div>

          <!-- Office Hours -->
          <div>
            <h4 class="text-lg font-semibold mb-4">Office Hours</h4>
            <ul class="space-y-2 text-zinc-400">
              <li>Saturday - Thursday</li>
              <li>10:00 AM - 7:00 PM</li>
              <li class="pt-2">Friday: Closed</li>
            </ul>
          </div>
        </div>

        <div class="border-t border-zinc-800 mt-12 pt-8 text-center text-zinc-500 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} Rufaida Global Education. All rights reserved.</p>
        </div>
      </Container>
    </section>
  </div>
</template>
