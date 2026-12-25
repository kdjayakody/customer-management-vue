<template>
  <q-page class="bg-black text-white">
    <!-- Hero Section -->
    <section class="q-pt-md q-pb-xl row relative-position overflow-hidden bg-grid">
      <!-- Background Elements -->
      <div class="absolute-top-right q-pa-xl opacity-20">
        <div class="blob bg-secondary blur-max"></div>
      </div>
      <div class="absolute-bottom-left q-pa-xl opacity-10">
        <div class="blob bg-white blur-max"></div>
      </div>

      <div class="content-width row q-col-gutter-xl z-10">
        <div class="col-12 col-md-6 relative-position">
          <!-- Modern Badge -->
          <div class="inline-block q-mb-lg bg-grey-9 q-px-sm q-py-xs rounded-borders border-light">
            <q-badge color="secondary" rounded class="q-mr-sm">NEW</q-badge>
            <span class="text-caption text-grey-4">AI-Powered Analytics 2.0</span>
          </div>

          <h1 class="text-h3 q-mt-none q-mb-md text-weight-bold lh-tight font-rubik">
            Building <br />
            <span class="text-gradient">Trust</span> Through <br />
            Better Data.
          </h1>

          <p
            class="text-subtitle1 text-grey-4 q-mb-lg lh-base text-weight-regular"
            style="max-width: 500px"
          >
            The all-in-one Customer Management System designed to streamline your workflow and boost
            retention rates effortlessly.
          </p>

          <div class="row q-gutter-md">
            <q-btn
              rounded
              color="secondary"
              size="md"
              padding="12px 32px"
              label="Get Started"
              no-caps
              class="shadow-10 hover-lift text-weight-bold"
            />
            <q-btn
              rounded
              outline
              color="white"
              size="md"
              padding="12px 24px"
              label="Watch Video"
              no-caps
              icon="play_circle_outline"
              class="hover-border-glow"
            />
          </div>

          <div class="row items-center q-mt-xl text-grey-6">
            <div class="row q-gutter-sm q-mr-md">
              <q-avatar
                size="32px"
                class="border-white"
                style="margin-left: -10px"
                v-for="n in 4"
                :key="n"
              >
                <img :src="`https://cdn.quasar.dev/img/avatar${n}.jpg`" />
              </q-avatar>
            </div>
            <div>
              <div class="text-weight-bold text-white">2,000+</div>
              <div class="text-caption">Happy Companies</div>
            </div>
          </div>
        </div>

        <div class="col-12 col-md-6 relative-position">
          <q-img
            src="~assets/dashboard-hero.png"
            class="rounded-borders shadow-24 tilt-card-3d border-glow-subtle"
          />
          <!-- Floating Stats Card (Decorative) -->
          <div
            class="absolute-bottom-left q-pa-md bg-dark-glass rounded-borders shadow-10 floating-card"
            style="bottom: 40px; left: -20px; width: 200px"
          >
            <div class="row items-center q-mb-sm">
              <q-icon name="trending_up" color="green-4" size="20px" class="q-mr-sm" />
              <div class="text-caption text-grey-4">Revenue Growth</div>
            </div>
            <div class="text-h5 text-weight-bold text-white">+125%</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Stats Section -->
    <section class="q-py-xl bg-dark-page">
      <div class="content-width row justify-center q-col-gutter-lg text-center">
        <div class="col-6 col-md-3">
          <div class="text-h3 text-weight-bold text-secondary">10k+</div>
          <div class="text-grey-5 q-mt-sm">Active Users</div>
        </div>
        <div class="col-6 col-md-3">
          <div class="text-h3 text-weight-bold text-white">99%</div>
          <div class="text-grey-5 q-mt-sm">Satisfaction</div>
        </div>
        <div class="col-6 col-md-3">
          <div class="text-h3 text-weight-bold text-secondary">24/7</div>
          <div class="text-grey-5 q-mt-sm">Customer Support</div>
        </div>
        <div class="col-6 col-md-3">
          <div class="text-h3 text-weight-bold text-white">50+</div>
          <div class="text-grey-5 q-mt-sm">Integrations</div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="q-py-xl relative-position">
      <div class="content-width q-px-md">
        <div class="text-center q-mb-xl">
          <h2 class="text-h3 text-weight-bold q-mb-md">Powerful Features</h2>
          <p class="text-grey-5 text-h6" style="max-width: 600px; margin: 0 auto">
            Everything you need to manage your customer relationships, all in one place.
          </p>
        </div>

        <div class="row q-col-gutter-lg">
          <div class="col-12 col-md-4" v-for="(feature, idx) in features" :key="idx">
            <q-card class="bg-dark q-pa-lg h-full feature-card no-shadow border-light">
              <q-card-section>
                <q-icon
                  :name="feature.icon"
                  color="secondary"
                  size="40px"
                  class="q-mb-md box-glow"
                />
                <div class="text-h5 text-weight-bold q-mb-sm">{{ feature.title }}</div>
                <div class="text-grey-5 lh-base">{{ feature.desc }}</div>
              </q-card-section>
            </q-card>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials -->
    <section id="about" class="q-py-xl bg-dark-page">
      <div class="content-width q-px-md">
        <div class="row items-center q-col-gutter-xl">
          <div class="col-12 col-md-5">
            <div class="text-secondary text-weight-bold text-uppercase q-mb-md">Testimonials</div>
            <h2 class="text-h3 text-weight-bold q-mb-lg">Trusted by Leaders</h2>
            <p class="text-grey-5 text-h6 q-mb-lg">
              See what our customers have to say about how we helped them grow.
            </p>
            <q-btn outline color="white" label="View All Stories" rounded no-caps />
          </div>
          <div class="col-12 col-md-7">
            <q-card class="bg-black q-pa-lg border-gradient">
              <q-card-section>
                <div class="row items-center q-mb-md">
                  <q-avatar size="50px" class="bg-grey-8">
                    <span class="text-h6">JD</span>
                  </q-avatar>
                  <div class="q-ml-md">
                    <div class="text-weight-bold">John Doe</div>
                    <div class="text-grey-6 text-caption">CEO, TechCorp</div>
                  </div>
                  <q-space />
                  <div class="row text-warning">
                    <q-icon name="star" v-for="n in 5" :key="n" />
                  </div>
                </div>
                <p class="text-h6 text-grey-4 text-italic">
                  "This CMS completely transformed how we handle our client data. The interface is
                  stunning and the features are exactly what we needed."
                </p>
              </q-card-section>
            </q-card>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section id="pricing" class="q-py-xl text-center relative-position overflow-hidden">
      <div class="absolute-center opacity-10">
        <div class="blob bg-secondary" style="width: 500px; height: 500px"></div>
      </div>
      <div class="content-width q-px-md relative-position z-10">
        <h2 class="text-h3 text-weight-bold q-mb-md">Ready to Scale Your Business?</h2>
        <p class="text-h6 text-grey-5 q-mb-xl">
          Join thousands of businesses managing their customers better.
        </p>
        <q-btn
          rounded
          color="white"
          text-color="black"
          size="lg"
          label="Start Your Free Trial"
          no-caps
          padding="12px 40px"
          class="shadow-10 hover-pop"
        />
      </div>
    </section>
  </q-page>
</template>

<script setup>
const features = [
  {
    title: '360° Customer View',
    desc: 'Get a complete overview of every customer interaction, purchase history, and preference in one dashboard.',
    icon: 'visibility',
  },
  {
    title: 'Automated Workflows',
    desc: 'Save time by automating repetitive tasks like follow-up emails, data entry, and lead assignment.',
    icon: 'psychology', // AI/Automation feel
  },
  {
    title: 'Advanced Analytics',
    desc: 'Make data-driven decisions with real-time reports and visual insights into your sales pipeline.',
    icon: 'analytics',
  },
  {
    title: 'Secure Data',
    desc: 'Enterprise-grade security ensures your customer data is always protected and compliant.',
    icon: 'security',
  },
  {
    title: 'Team Collaboration',
    desc: 'Assign tasks, share notes, and collaborate seamlessly with your team members.',
    icon: 'groups',
  },
  {
    title: 'Mobile Access',
    desc: 'Access your CRM from anywhere with our fully responsive mobile compatible interface.',
    icon: 'smartphone',
  },
]
</script>

<style scoped lang="scss">
.min-h-screen {
  min-height: 95vh;
}
.content-width {
  max-width: 1400px; /* Wider for modern look */
  margin: 0 auto;
  width: 100%;
}
.lh-tight {
  line-height: 1.1;
}
.lh-base {
  line-height: 1.6;
}
.tracking-widest {
  letter-spacing: 2px;
}
.bg-dark-page {
  background-color: #050505;
}

/* Backgrounds */
.bg-grid {
  background-size: 40px 40px;
  background-image:
    linear-gradient(to right, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
}

/* Glass/Glow Effects */
.blob {
  border-radius: 50%;
  width: 400px;
  height: 400px;
}
.blur-max {
  filter: blur(100px);
}
.opacity-20 {
  opacity: 0.2;
}
.opacity-10 {
  opacity: 0.1;
}
.z-10 {
  z-index: 10;
}

.bg-dark-glass {
  background: rgba(20, 20, 20, 0.8);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.text-gradient {
  background: linear-gradient(to right, #ffffff, #d32f2f);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* Cards & Interactions */
.feature-card {
  transition: all 0.4s ease;
  &:hover {
    transform: translateY(-8px);
    background-color: #151515;
    border-color: rgba(211, 47, 47, 0.3);
    .box-glow {
      text-shadow: 0 0 15px rgba(211, 47, 47, 0.6);
    }
  }
}

.tilt-card-3d {
  transform: perspective(1000px) rotateY(-10deg) rotateX(2deg);
  transition: transform 0.5s ease;
  &:hover {
    transform: perspective(1000px) rotateY(-5deg) rotateX(1deg) scale(1.02);
  }
}

.floating-card {
  animation: float 6s ease-in-out infinite;
}

@keyframes float {
  0% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-15px);
  }
  100% {
    transform: translateY(0px);
  }
}

.hover-lift {
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 40px rgba(211, 47, 47, 0.4);
  }
}

.hover-border-glow:hover {
  background: rgba(255, 255, 255, 0.1);
  box-shadow: 0 0 20px rgba(255, 255, 255, 0.1);
}

/* Borders */
.border-light {
  border: 1px solid rgba(255, 255, 255, 0.1);
}
.border-white {
  border: 2px solid #000;
}
.border-glow-subtle {
  box-shadow: 0 0 50px rgba(211, 47, 47, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.border-gradient {
  border: 1px solid transparent;
  background:
    linear-gradient(#000, #000) padding-box,
    linear-gradient(45deg, #d32f2f, transparent) border-box;
}
</style>
