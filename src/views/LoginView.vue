<template>
  <div>
    <div>
      <p>email: {{ loginForm.email }}</p>
      <input type="text" v-model="loginForm.email">
    </div>
    <div>
      <p>password</p>
      <input type="text" v-model="loginForm.password">
    </div>
    <br>
    <button v-on:click="submit">Submit</button>
  </div>
  <hr>
  <h4 v-if="loginSuccess != null">
    {{ loginSuccess }}
  </h4>

  <code>{{ response.data }}</code>
</template>

<script>
import axios from 'axios';

export default {
  emits: ['loggedIn'],
  data() {
    return {
      loginForm: {
        email: '',
        password: '',
      },
      loginSuccess: null,
      authToken: '',
      response: ''
    }
  },
  methods: {
    async submit() {
      this.loginSuccess = 'Submitting...'
      await this.apiPostRequest('http://localhost:8000/api/auth/login', this.loginForm);
      if (this.response.status != 200) {
        this.loginSuccess = "Login failed";
        return;
      }
      this.loginSuccess = "Logged in";
      this.authToken = this.response.data.token;

      localStorage.setItem('authToken', this.authToken);
      axios.defaults.headers.common['Authorization'] = `Bearer ${this.authToken}`;

      this.$emit("loggedIn", this.authToken);
      this.$router.push('/');
    },

    async apiPostRequest(url, params) {
      await axios.post(url, params, { withCredentials: true })
        .then(response => {
          this.response = response;
        })
        .catch(error => {
          this.response = error;
        })
    }
  },
}
</script>
<style></style>
