<template>
  <nav>
    <router-link to="/">Home</router-link> |
    <router-link to="/about">About</router-link> |
    <router-link to="/courses">Courses</router-link> |
    <router-link to="/lessons">Lessons</router-link> |
    <template v-if="!isAuthenticated">
      <router-link to="/login">Login</router-link> |
      <router-link to="/register">Register</router-link>
    </template>
    <template v-else>
      <a href="#" @click.prevent="logout">Logout</a>
    </template>
  </nav>
  <router-view/>
</template>

<script>
export default {
  name: 'App',
  computed: {
    isAuthenticated() {
      return !!localStorage.getItem('token');
    }
  },
  methods: {
    logout() {
      let token = localStorage.getItem("token")
      let headers = new Headers()
      headers.append("Content-Type", "application/json")
      headers.append("Authorization", `Bearer ${token}`)
      fetch("http://127.0.0.1:8000/api/logout", {
        method: "POST",
        headers: headers,
      })
      .then(response => {
        return response.json()
      })
      .then(data => {
        console.log(data)
        localStorage.removeItem('token');
        window.location.reload()
      })
      .catch(error => {
        console.log(error)
        localStorage.removeItem('token');
        window.location.reload()
      })
    }
  }
}
</script>

<style>
  /* *{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  } */
 #app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  /* text-align: center;*/
  color: #2c3e50; 
}

nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
}

nav a.router-link-exact-active {
  color: #42b983;
}
</style>
