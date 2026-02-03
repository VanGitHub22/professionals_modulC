<template>
  <div class="container">
    <div class="row" v-for="course in courses.data" :key="course.id">
        <p>{{ course.name }}</p>
        <p>{{ course.description }}</p>
        <p>{{ course.duration }}</p>
        <p>{{ course.price }}р</p>
        <p>{{ course.start_date }}</p>
        <p>{{ course.end_date }}</p>
    </div>
  </div>
</template>

<script>

export default {
  data(){
    return {
        courses: []
    }
  },
  mounted(){
    fetch("http://127.0.0.1:8000/api/courses")
    .then(res => res.json())
    .then(data => this.courses = data)
    .then(err => console.log(err.message))
  }
}
</script>

<style>
    .row{
        box-shadow: 0 0 8px 0 rgba(37, 37, 37, 0.2);
    }
    
</style>
