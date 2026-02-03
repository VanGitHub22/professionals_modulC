<template>
  <div class="login">
        <input v-model="this.form.email" type="email" id="name" placeholder="email">
        <input v-model="this.form.password" type="password" id="password" placeholder="пароль">
        <input type="submit" @click="auth()" value="Войти">
  </div>
</template>

<script>
  export default {
    data(){
      return {
        form: {
          email: "",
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
        fetch("http://127.0.0.1:8000/api/login", {
          method: "POST",
          headers: headers,
          body: JSON.stringify(this.form),
          credentials: 'include' // тоже не понял зачем
        })
        .then(response => {return response.json()}) // переделать в json 
        .then(data => {
          localStorage.setItem('token', data.token)
          console.log(data.token)
          window.location.href = "/courses"
        });
      }
    }
  }
</script>