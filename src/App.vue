<template>
  <div id="app">
    <header>
      <nav>
        <router-link to="/">Главная</router-link> |
        <router-link to="/about">О нас</router-link>
      </nav>
    </header>
    <main>
      <router-view />
    </main>
    <footer>
      <p>Мой магазин &copy; 2026</p>
    </footer>
  </div>
</template>

<script setup>
// Здесь можно добавить общую логику
</script>

<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
}
header {
  background: #f8f9fa;
  padding: 1rem;
  text-align: center;
}
nav a {
  margin: 0 1rem;
  text-decoration: none;
  color: #007bff;
}
nav a.router-link-active {
  font-weight: bold;
}
main {
  padding: 2rem;
}
footer {
  text-align: center;
  padding: 1rem;
  background: #f8f9fa;
}
</style>