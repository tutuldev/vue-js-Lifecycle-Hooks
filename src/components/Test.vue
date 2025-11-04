<template>
  <div class="p-4 bg-blue-100 rounded">
    <h2>{{ title }}</h2>
    <p>{{ message }}</p>
    <button @click="sayHello">Click Me</button>
  </div>
</template>

<script>
export default {
  name: 'TestComponent', // component name
  props: {
    title: String, // parent থেকে title পাঠানো যাবে
  },
  data() {
    return {
      message: 'Hello from Test Component!'
    }
  },
  methods: {
    sayHello() {
      alert(this.message);
    }
  }
}
</script>

<style scoped>
h2 {
  color: #1e40af;
}
</style>
