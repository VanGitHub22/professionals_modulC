<template>
  <div class="container">
    <div class="row" v-for="lesson in lessons.data" :key="lesson.id">
        <p>{{ lesson.name }}</p>
        <p>{{ lesson.description }}</p>
        <p>{{ lesson.link }}</p>
        <p>{{ lesson.duration }}</p>
        <p>{{ lesson.course_id }}</p>
    </div>
  </div>
</template>

<script>

export default {
  data(){
    return {
        lessons: []
    }
  },
  mounted(){
    fetch("http://127.0.0.1:8000/api/lessons")
    .then(res => res.json())
    .then(data => this.lessons = data)
    .then(err => console.log(err.message))
  }
}
</script>

<style>
    .row{
        box-shadow: 0 0 8px 0 rgba(37, 37, 37, 0.2);
    }
    
</style>
