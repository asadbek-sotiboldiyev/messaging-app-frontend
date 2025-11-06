<script>

export default {
  props: {
    chats: {
      type: Array,
      required: true
    },
  },
  data() {
    return {
    }
  },
}
</script>

<template>

  <h3>
    <div v-for="chat in chats" v-bind:key="chat.id">
      <h3>{{ chat.user.name }}</h3>
      <p>{{ chat.user.email }}</p>
      <hr>
    </div>
  </h3>

</template>

<style></style>
