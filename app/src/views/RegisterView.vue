<template>
  <div class="login">
        <input v-model="this.form.email" type="email" placeholder="email">
        <input v-model="this.form.name" type="text" placeholder="name">
        <input v-model="this.form.course" type="text" placeholder="course">
        <input v-model="this.form.date" type="date" placeholder="date">
        <input v-model="this.form.password" type="password" id="password" placeholder="пароль">
        <input type="submit" @click="auth()" value="Зарегистрироваться">
  </div>
</template>

<script>
  export default {
    data(){
      return {
        form: {
          email: "",
          name: "",
          course: "",
          date: "",
          password: ""
        }
      }
    },
    mounted(){
      
    },
    methods:{
      auth(){
        let headers = new Headers()
        headers.append("Content-Type", "application/json")
        fetch("http://127.0.0.1:8000/api/register", {
          method: "POST",
          headers: headers,
          body: JSON.stringify(this.form),
          credentials: 'include'
        })
        .then(response => {return response.json()}) 
        .then(window.location.href = "/login")
      }
    }
  }
</script>