<template>
  <q-layout view="lHh Lpr lFf">
    <q-header class="bg-primary text-white" height-hint="98">
      <q-toolbar class="q-py-md q-px-lg">
        <q-btn flat no-caps no-wrap class="q-ml-xs text-h5 text-weight-bold font-rubik" to="/">
          <q-icon name="dashboard" color="secondary" size="28px" class="q-mr-sm" />
          CMS Core
        </q-btn>

        <q-space />

        <div class="gt-sm row q-gutter-md">
          <q-btn flat rounded label="Home" to="/" />
          <q-btn flat rounded label="Features" />
          <q-btn flat rounded label="Pricing" />
          <q-btn flat rounded label="About" />
        </div>

        <q-space />

        <div class="row q-gutter-sm">
          <q-btn outline rounded color="white" label="Log In" class="q-px-md" />
          <q-btn unelevated rounded color="secondary" label="Sign Up" class="q-px-md text-white" />
        </div>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>

    <q-footer class="bg-black text-white q-py-lg">
      <div class="row justify-center q-gutter-lg">
        <a href="#" class="text-white text-decoration-none">Privacy Policy</a>
        <a href="#" class="text-white text-decoration-none">Terms of Service</a>
        <a href="#" class="text-white text-decoration-none">Contact Us</a>
      </div>
      <div class="text-center q-mt-md text-grey-6">&copy; 2024 CMS Core. All rights reserved.</div>
    </q-footer>
  </q-layout>
</template>

<script setup>
// No script needed for this simple layout update
</script>

<style lang="scss">
.font-rubik {
  font-family: 'Rubik', sans-serif;
}
.text-decoration-none {
  text-decoration: none;
}
</style>
