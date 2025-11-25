<template>
  <div id="app">
    <header>
      <h1>Calculadora Vue 3</h1>
      <p>Operaciones básicas con interfaz moderna</p>
    </header>
    
    <main>
      <Calculator />
    </main>
    
    <footer>
      <p>Desarrollado con Vue 3 - Composition API</p>
    </footer>
  </div>
</template>

<script setup>
import Calculator from './components/Calculator.vue'
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 
               'Helvetica Neue', Arial, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

header {
  text-align: center;
  color: white;
  margin-bottom: 30px;
}

header h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

header p {
  font-size: 1.1rem;
  opacity: 0.9;
}

main {
  width: 100%;
  max-width: 400px;
}

footer {
  margin-top: 30px;
  text-align: center;
  color: white;
  font-size: 0.9rem;
  opacity: 0.8;
}


</style>