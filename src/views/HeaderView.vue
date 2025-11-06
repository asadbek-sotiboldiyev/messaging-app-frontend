<template>
  <div>
    <router-link to="/">Main</router-link> |
    <router-link v-if="Object.keys(user).length === 0" to="login">Login</router-link>
    <router-link v-else to="/profile">{{ user.name }}</router-link>
    <hr>
  </div>
</template>
<script>
export default {
  props: {
    user: {
      type: Object,
      required: true
    }
  }
}
</script>
<style></style>
