<script setup>
definePageMeta({
  layout: "default",
});

useHead({
  title: "About Us - Rufaida Global Education",
  meta: [
    {
      name: "description",
      content:
        "Learn about Rufaida Global Education - over a decade of experience helping Bangladeshi students achieve their dreams of studying abroad.",
    },
  ],
});

const milestones = [
  { year: "2014", event: "Founded in Dhaka with a mission to democratize international education" },
  { year: "2016", event: "Established first partnerships with UK and Australian universities" },
  { year: "2018", event: "Expanded services to include North American destinations" },
  { year: "2020", event: "Launched virtual counseling to support students nationwide" },
  { year: "2022", event: "Celebrated 4000+ successful student placements" },
  { year: "2024", event: "Partnered with 1000+ universities across 20+ countries" },
];

const stats = [
  { number: "10+", label: "Years of Experience" },
  { number: "5000+", label: "Students Placed" },
  { number: "1000+", label: "Partner Universities" },
  { number: "98%", label: "Visa Success Rate" },
];

const values = [
  {
    title: "Student-First Approach",
    description:
      "Every decision we make prioritizes our students' success. We listen, understand, and tailor our guidance to each individual's goals and circumstances.",
    icon: "mdi:account-heart-outline",
  },
  {
    title: "Integrity & Transparency",
    description:
      "We provide honest advice about opportunities, challenges, and realistic expectations. No hidden fees, no false promises.",
    icon: "mdi:shield-check-outline",
  },
  {
    title: "Excellence in Service",
    description:
      "Our team maintains the highest standards in counseling, documentation, and support throughout your journey.",
    icon: "mdi:star-outline",
  },
  {
    title: "Continuous Innovation",
    description:
      "We stay updated with the latest admission trends, visa policies, and scholarship opportunities to give you an edge.",
    icon: "mdi:lightbulb-outline",
  },
];

const team = [
  {
    name: "Dr. Rufaida Khan",
    role: "Founder & CEO",
    bio: "PhD in Education Policy from University of Oxford. 15+ years in international education consulting.",
    icon: "mdi:account-circle-outline",
  },
  {
    name: "Mohammad Hasan",
    role: "Head of UK & Europe Admissions",
    bio: "Former admissions officer at University of Edinburgh. Expert in UK university applications.",
    icon: "mdi:account-circle-outline",
  },
  {
    name: "Fatima Rahman",
    role: "Head of North America Programs",
    bio: "MBA from University of Toronto. Specialized in US and Canadian university placements.",
    icon: "mdi:account-circle-outline",
  },
  {
    name: "Tanvir Ahmed",
    role: "Visa & Immigration Lead",
    bio: "Certified immigration consultant with 98% visa success rate across all destinations.",
    icon: "mdi:account-circle-outline",
  },
];

const partnerships = [
  { region: "North America", count: "300+", countries: "USA, Canada" },
  { region: "United Kingdom", count: "200+", countries: "England, Scotland, Wales, N. Ireland" },
  { region: "Australia & NZ", count: "150+", countries: "Australia, New Zealand" },
  { region: "Europe", count: "250+", countries: "Germany, France, Netherlands, Ireland" },
  { region: "Asia", count: "100+", countries: "Malaysia, Singapore, Japan, South Korea" },
];
</script>

<template>
  <div>
    <!-- Hero Section -->
    <section class="py-16 md:py-24 bg-gradient-to-br from-blue-50 to-white">
      <Container>
        <div class="text-center max-w-3xl mx-auto">
          <h1 class="text-4xl md:text-5xl font-bold text-zinc-900 mb-6">
            About <span class="text-blue-600">Rufaida Global Education</span>
          </h1>
          <p class="text-lg md:text-xl text-zinc-600 mb-8">
            For over a decade, we have been transforming the dreams of Bangladeshi students into
            reality, guiding them to prestigious universities around the world.
          </p>
        </div>
      </Container>
    </section>

    <!-- Our Story Section -->
    <section class="py-16 md:py-20">
      <Container>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl md:text-4xl font-bold text-zinc-900 mb-6">Our Story</h2>
            <div class="space-y-4 text-zinc-600">
              <p>
                Rufaida Global Education was founded in 2014 by Dr. Rufaida Khan, who experienced
                firsthand the challenges Bangladeshi students face when pursuing international
                education. Having navigated the complex journey herself, she envisioned an
                organization that would make quality education abroad accessible to every deserving
                student.
              </p>
              <p>
                What started as a small consultancy in Dhanmondi has grown into Bangladesh's most
                trusted education advisory service. Today, we proudly serve students from all
                corners of the country, maintaining the same personalized approach that defined our
                early days.
              </p>
              <p>
                Our success is measured not by numbers alone, but by the transformed lives of
                thousands of students who have gone on to study at world-renowned institutions and
                build successful careers globally.
              </p>
            </div>
          </div>
          <div class="bg-zinc-100 rounded-2xl p-8">
            <h3 class="text-xl font-semibold text-zinc-900 mb-6">Our Journey</h3>
            <div class="space-y-4">
              <div
                v-for="milestone in milestones"
                :key="milestone.year"
                class="flex gap-4 items-start"
              >
                <span
                  class="text-sm font-bold text-blue-600 bg-blue-100 px-3 py-1 rounded-full shrink-0"
                >
                  {{ milestone.year }}
                </span>
                <p class="text-zinc-600 text-sm">{{ milestone.event }}</p>
              </div>
            </div>
          </div>
        </div>
      </Container>
    </section>

    <!-- Stats Section -->
    <section class="py-16 md:py-20 bg-blue-600">
      <Container>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
          <div v-for="stat in stats" :key="stat.label" class="text-center">
            <div class="text-4xl md:text-5xl font-bold text-white mb-2">{{ stat.number }}</div>
            <div class="text-blue-100 text-sm md:text-base">{{ stat.label }}</div>
          </div>
        </div>
      </Container>
    </section>

    <!-- Our Values Section -->
    <section class="py-16 md:py-20">
      <Container>
        <div class="text-center mb-12">
          <h2 class="text-3xl md:text-4xl font-bold text-zinc-900 mb-4">Our Values</h2>
          <p class="text-zinc-600 max-w-2xl mx-auto">
            The principles that guide every interaction and decision at Rufaida Global Education
          </p>
        </div>
        <div class="grid md:grid-cols-2 gap-8">
          <div
            v-for="value in values"
            :key="value.title"
            class="flex gap-4 p-6 bg-white border border-zinc-200 rounded-xl"
          >
            <div
              class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center shrink-0"
            >
              <Icon :name="value.icon" class="text-2xl text-blue-600" />
            </div>
            <div>
              <h3 class="text-xl font-semibold text-zinc-900 mb-2">{{ value.title }}</h3>
              <p class="text-zinc-600">{{ value.description }}</p>
            </div>
          </div>
        </div>
      </Container>
    </section>

    <!-- Leadership Team Section -->
    <section class="py-16 md:py-20 bg-zinc-50">
      <Container>
        <div class="text-center mb-12">
          <h2 class="text-3xl md:text-4xl font-bold text-zinc-900 mb-4">Our Leadership Team</h2>
          <p class="text-zinc-600 max-w-2xl mx-auto">
            Experienced professionals dedicated to your educational success
          </p>
        </div>
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="member in team"
            :key="member.name"
            class="bg-white p-6 rounded-xl border border-zinc-200 text-center"
          >
            <div
              class="w-20 h-20 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4"
            >
              <Icon :name="member.icon" class="text-4xl text-blue-600" />
            </div>
            <h3 class="text-lg font-semibold text-zinc-900 mb-1">{{ member.name }}</h3>
            <p class="text-blue-600 text-sm font-medium mb-3">{{ member.role }}</p>
            <p class="text-zinc-600 text-sm">{{ member.bio }}</p>
          </div>
        </div>
      </Container>
    </section>

    <!-- Global Partnerships Section -->
    <section class="py-16 md:py-20">
      <Container>
        <div class="text-center mb-12">
          <h2 class="text-3xl md:text-4xl font-bold text-zinc-900 mb-4">Global Partnerships</h2>
          <p class="text-zinc-600 max-w-2xl mx-auto">
            Strong relationships with universities worldwide ensure our students have access to the
            best opportunities
          </p>
        </div>
        <div class="grid md:grid-cols-3 lg:grid-cols-5 gap-4">
          <div
            v-for="partner in partnerships"
            :key="partner.region"
            class="p-5 bg-white border border-zinc-200 rounded-xl text-center hover:border-blue-300 transition-colors"
          >
            <div class="text-3xl font-bold text-blue-600 mb-2">{{ partner.count }}</div>
            <h3 class="text-lg font-semibold text-zinc-900 mb-1">{{ partner.region }}</h3>
            <p class="text-sm text-zinc-500">{{ partner.countries }}</p>
          </div>
        </div>
      </Container>
    </section>

    <!-- Trust & Accreditations Section -->
    <section class="py-16 md:py-20 bg-zinc-50">
      <Container>
        <div class="text-center mb-12">
          <h2 class="text-3xl md:text-4xl font-bold text-zinc-900 mb-4">
            Trusted & Accredited
          </h2>
          <p class="text-zinc-600 max-w-2xl mx-auto">
            Our credentials and affiliations reflect our commitment to maintaining the highest
            standards
          </p>
        </div>
        <div class="grid md:grid-cols-3 gap-6">
          <div class="bg-white p-6 rounded-xl border border-zinc-200 text-center">
            <div class="w-14 h-14 bg-blue-600 rounded-full flex items-center justify-center mx-auto mb-4">
              <Icon name="mdi:certificate-outline" class="text-2xl text-white" />
            </div>
            <h3 class="text-lg font-semibold text-zinc-900 mb-2">BAIRA Certified</h3>
            <p class="text-zinc-600 text-sm">
              Licensed member of Bangladesh Association of International Recruiting Agencies
            </p>
          </div>
          <div class="bg-white p-6 rounded-xl border border-zinc-200 text-center">
            <div class="w-14 h-14 bg-blue-600 rounded-full flex items-center justify-center mx-auto mb-4">
              <Icon name="mdi:check-decagram-outline" class="text-2xl text-white" />
            </div>
            <h3 class="text-lg font-semibold text-zinc-900 mb-2">British Council Partner</h3>
            <p class="text-zinc-600 text-sm">
              Official partner for UK education services and IELTS preparation
            </p>
          </div>
          <div class="bg-white p-6 rounded-xl border border-zinc-200 text-center">
            <div class="w-14 h-14 bg-blue-600 rounded-full flex items-center justify-center mx-auto mb-4">
              <Icon name="mdi:earth" class="text-2xl text-white" />
            </div>
            <h3 class="text-lg font-semibold text-zinc-900 mb-2">ICEF Certified Agent</h3>
            <p class="text-zinc-600 text-sm">
              Internationally recognized certification for ethical education consulting
            </p>
          </div>
        </div>
      </Container>
    </section>

    <!-- CTA Section -->
    <section class="py-16 md:py-20 bg-gradient-to-br from-blue-600 to-blue-700">
      <Container>
        <div class="text-center max-w-2xl mx-auto">
          <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">
            Ready to Start Your Journey?
          </h2>
          <p class="text-blue-100 mb-8">
            Schedule a free consultation with our expert counselors and take the first step toward
            your international education goals.
          </p>
          <a
            href="/#contact"
            class="inline-block px-8 py-4 bg-white text-blue-600 font-semibold rounded-lg hover:bg-blue-50 transition-colors"
          >
            Book Free Counseling
          </a>
        </div>
      </Container>
    </section>
  </div>
</template>
