<template>
  <div>
    <h1>{{ message }}</h1>
    <button @click="changeMessage">Change Message</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      message: "Hello Vue!"
    };
  },
  created() {
    alert("✅ Component created");
  },
  mounted() {
    alert("✅ Component mounted");
  },
  updated() {
    alert("♻️ Component updated");
  },
  unmounted() {
    alert("❌ Component destroyed");
  },
  methods: {
    changeMessage() {
      this.message = "Message changed!";
    }
  }
};
</script>
