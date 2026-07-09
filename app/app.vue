<template>
  <main>
    <NuxtRouteAnnouncer />

    <h1>Nuxt ViewTransition.ready rejection reproduction</h1>

    <nav>
      <NuxtLink to="/">
        Home
      </NuxtLink>
      <NuxtLink to="/target">
        Target
      </NuxtLink>
    </nav>

    <NuxtPage />
  </main>
</template>
