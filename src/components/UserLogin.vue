<template>
  <div class="login">
    <h2>Login</h2>
    <form @submit.prevent="handleLogin">
      <div>
        <label for="username">Username:</label>
        <input type="text" v-model="username" required />
      </div>
      <div>
        <label for="password">Password:</label>
        <input type="password" v-model="password" required />
      </div>
      <button type="submit">Login</button>

      <!-- tampilkan kalau ada error -->
      <p v-if="errorMessage" class="error">{{ errorMessage }}</p>
    </form>
  </div>
</template>

<script>
export default {
  name: "UserLogin",
  data() {
    return {
      username: "",
      password: "",
      errorMessage: "",
    };
  },
  methods: {
    handleLogin() {
      if (this.username === "admin" && this.password === "admin") {
        this.errorMessage = "";
        this.$emit("loginSuccess");
      } else {
        this.errorMessage = "invalid user or pass";
      }
    },
  },
};
</script>

<style>
.login {
  max-width: 320px;
  margin: 40px auto;
  border: 1px solid #ddd;
  padding: 20px;
  border-radius: 6px;
}
.error {
  color: red;
  margin-top: 10px;
}
</style>
