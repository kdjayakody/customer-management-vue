<template>
  <q-layout view="lHh Lpr lff">
    <q-header class="bg-primary text-white" height-hint="98">
      <q-toolbar class="q-py-md q-px-lg">
        <q-btn flat no-caps no-wrap class="q-ml-xs text-h5 text-weight-bold font-rubik" to="/">
          <q-icon name="dashboard" color="secondary" size="28px" class="q-mr-sm" />
          CMS Core
        </q-btn>

        <q-space />

        <div class="gt-sm row q-gutter-md">
          <q-btn flat rounded label="Home" to="/" />
          <q-btn flat rounded label="Features" @click="scrollToSection('features')" />
          <q-btn flat rounded label="Pricing" @click="scrollToSection('pricing')" />
          <q-btn flat rounded label="About" @click="scrollToSection('about')" />
        </div>

        <q-space />

        <div class="gt-xs row q-gutter-sm">
          <q-btn outline rounded color="white" label="Log In" class="q-px-md" />
          <q-btn unelevated rounded color="secondary" label="Sign Up" class="q-px-md text-white" />
        </div>

        <q-btn class="lt-md" flat round dense icon="menu" aria-label="Open menu">
          <q-menu class="bg-white text-dark">
            <q-list class="text-dark" style="min-width: 180px">
              <q-item clickable v-close-popup to="/">
                <q-item-section>Home</q-item-section>
              </q-item>
              <q-item clickable v-close-popup @click="scrollToSection('features')">
                <q-item-section>Features</q-item-section>
              </q-item>
              <q-item clickable v-close-popup @click="scrollToSection('pricing')">
                <q-item-section>Pricing</q-item-section>
              </q-item>
              <q-item clickable v-close-popup @click="scrollToSection('about')">
                <q-item-section>About</q-item-section>
              </q-item>
              <q-separator />
              <q-item clickable v-close-popup>
                <q-item-section>Log In</q-item-section>
              </q-item>
              <q-item clickable v-close-popup>
                <q-item-section>Sign Up</q-item-section>
              </q-item>
            </q-list>
          </q-menu>
        </q-btn>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>

    <q-footer class="bg-black text-white q-py-lg">
      <div class="row justify-center q-gutter-lg">
        <span class="text-white">Privacy Policy</span>
        <span class="text-white">Terms of Service</span>
        <span class="text-white">Contact Us</span>
      </div>
      <div class="text-center q-mt-md text-grey-6">&copy; 2024 CMS Core. All rights reserved.</div>
    </q-footer>
  </q-layout>
</template>

<script setup>
import { nextTick } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

async function scrollToSection(id) {
  if (route.path !== '/') {
    await router.push('/')
  }

  await nextTick()
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}
</script>

<style lang="scss">
.font-rubik {
  font-family: 'Rubik', sans-serif;
}

.q-menu .q-item {
  color: #1d1d1d;
}
</style>
