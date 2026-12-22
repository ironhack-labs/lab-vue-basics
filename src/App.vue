<template>
  <div id="inicio">
    <Navbar />
    <main>
      <section :class="{ alternativo: fondoAlternativo }">
        <h1>Cuaderno de Vue</h1>
        <p>2 + 2 = {{ 2 + 2 }}</p>
        <p v-if="mostrarMensaje">{{ saludar() }}</p>
        <button @click="mostrarMensaje = !mostrarMensaje">
          {{ mostrarMensaje ? 'Ocultar' : 'Mostrar' }} mensaje
        </button>
        <button @click="cambiarFondo">Cambiar fondo</button>
      </section>

      <h2 id="apuntes">Mis apuntes</h2>
      <div class="posts">
        <article v-for="post in posts" :key="post.title">
          <h3>{{ post.title }}</h3>
          <strong>{{ post.description }}</strong>
          <p>{{ post.content }}</p>
        </article>
      </div>
    </main>
    <AppFooter />
  </div>
</template>

<script>
import Navbar from './components/Navbar.vue'
import AppFooter from './components/Footer.vue'

export default {
  components: { Navbar, AppFooter },
  data() {
    return {
      mostrarMensaje: true,
      fondoAlternativo: false,
      posts: [
        {
          title: '01 / Interpolación',
          description: 'Calcular en la plantilla',
          content: 'Las llaves dobles muestran el resultado de una expresión, como la suma de arriba.'
        },
        {
          title: '02 / Condiciones',
          description: 'Mostrar un mensaje',
          content: 'Cuando pulsas «Ocultar mensaje», la condición de v-if pasa a ser falsa y Vue retira el párrafo.'
        },
        {
          title: '03 / Listas',
          description: 'Repetir una tarjeta',
          content: 'Con v-for, Vue crea una tarjeta por cada apunte. Añadir otro objeto a la lista crea una tarjeta más.'
        }
      ]
    }
  },
  methods: {
    saludar() {
      return '¡Hola! Este saludo viene de una función de Vue.'
    },
    cambiarFondo() {
      this.fondoAlternativo = !this.fondoAlternativo
    }
  }
}
</script>

<style>
body { margin: 0; background: #f7f8f4; color: #173c36; font: 16px/1.5 system-ui, sans-serif; }
#inicio { width: min(92%, 980px); margin: auto; }
nav, footer { display: flex; justify-content: space-between; padding: 24px 0; gap: 12px; }
a { color: inherit; }
section { padding: clamp(20px, 5vw, 52px); background: #c9efda; border-radius: 20px; }
.alternativo { background: #ffdfa8; }
h1 { margin: 0; font-size: clamp(2rem, 6vw, 4rem); line-height: 1.1; }
button { font: inherit; cursor: pointer; background: #173c36; color: white; border: 0; border-radius: 8px; padding: 10px 16px; margin: 6px 6px 0 0; }
button:hover { background: #28655b; }
.posts { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 250px), 1fr)); gap: 16px; }
article { background: white; padding: 24px; border: 1px solid #dae4dc; border-radius: 16px; }
h3 { margin-top: 0; color: #267262; }
article p { margin-bottom: 0; }
</style>
