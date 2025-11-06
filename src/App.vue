<script>
import axios from 'axios';
import HeaderView from './views/HeaderView.vue';

export default {
  components: { HeaderView },
  data() {
    return {
      authToken: '',
      user: {},
      chats: []
    }
  },
  methods: {
    async loginHandler(token) {
      console.log("token handled", token);
      this.authToken = token;
    },
    async getUser() {
      const token = localStorage.getItem('authToken');
      if (token == undefined) this.$router.push('/login');

      const user = await axios.get('http://localhost:8000/api/user/getMe', {
        headers: {
          'Content-Type': 'application/json',
          Authorization: token ? `Bearer ${token}` : ''
        }
      });
      this.user = user.data
    },
    async loadChats() {
      console.log("getting chats");

      try {
        const token = localStorage.getItem('authToken');

        const res = await axios.get('http://localhost:8000/api/user/chats', {
          headers: {
            'Content-Type': 'application/json',
            Authorization: token ? `Bearer ${token}` : ''
          }
        });

        this.dataLoadStatus = 1;
        this.chats = res.data.data;

      } catch (err) {
        this.response = err.response || err;
        this.dataLoadStatus = 2;
        console.error(err);
      }

    }
  },
  mounted() {
    this.getUser();
    this.loadChats()
  },
}
</script>

<template>
  <HeaderView :user="user" />
  <RouterView @loggedIn="loginHandler" :user="user" :chats="chats" />
  <!-- <router-view v-slot="{ Component }">
    <component :is="Component" @loggedIn="loginHandler" />
  </router-view> -->
</template>

<style></style>
