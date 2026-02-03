<template>
    <div class="container">
        <div class="row">
            <input type="text" v-model="form.name" placeholder="name">
            <input type="text" v-model="form.description" placeholder="description">
            <input type="text" v-model="form.duration" placeholder="duration">
            <input type="text" v-model="form.price" placeholder="price">
            <input type="date" v-model="form.start_date" placeholder="start_date">
            <input type="date" v-model="form.end_date" placeholder="end_date">
            <button @click="create()">Создать</button>    
        </div>
        <div class="row" v-for="course in courses.data" :key="course.id">
            <input type="text" v-model="course.name">
            <input type="text" v-model="course.description">
            <input type="text" v-model="course.duration">
            <input type="text" v-model="course.price">
            <input type="text" v-model="course.start_date">
            <input type="text" v-model="course.end_date">
            <button @click="edit(course)">Изменить</button>
            <button @click="del(course)">Удалить</button>
        </div>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                courses: [],
                form: {
                    name: "",
                    description: "",
                    duration: "",
                    price: "",
                    start_date: "",
                    end_date: "",
                }
            }
        },
        mounted(){
            fetch("http://127.0.0.1:8000/api/courses")
            .then(res => res.json())
            .then(data => this.courses = data)
        },
        methods: {
            edit(course){
                let headers = new Headers()
                const token = localStorage.getItem("token")
                headers.append("Content-Type", "application/json")
                headers.append("Authorization", `Bearer ${token}`)
                fetch("http://127.0.0.1:8000/api/editCourse", {
                    method: "PATCH",
                    headers: headers,
                    body: JSON.stringify(course)
                })
                .then(response => {return response.json()})   
                // .then(
                //     fetch("http://127.0.0.1:8000/api/courses")
                //     .then(res => res.json())
                //     .then(data => this.courses = data)
                // )     
                // .then(location.reload())
                // .catch(location.reload())
            },
            del(course){
                let headers = new Headers()
                const token = localStorage.getItem("token")
                headers.append("Content-Type", "application/json")
                headers.append("Authorization", `Bearer ${token}`)
                fetch("http://127.0.0.1:8000/api/deleteCourse", {
                    method: "DELETE",
                    headers: headers,
                    body: JSON.stringify(course)
                })
                .then(response => {return response.json()})
                // .then(
                //     fetch("http://127.0.0.1:8000/api/courses")
                //     .then(res => res.json())
                //     .then(data => this.courses = data)
                // )  
                // .then(location.reload())
                // .catch(location.reload())
            },
            create(){
                let headers = new Headers()
                const token = localStorage.getItem("token")
                headers.append("Content-Type", "application/json")
                headers.append("Authorization", `Bearer ${token}`)
                fetch("http://127.0.0.1:8000/api/createCourse", {
                    method: "POST",
                    headers: headers,
                    body: JSON.stringify(this.form)
                })
                .then(response => {return response.json()})
                // .then(location.reload())
            }
        }
    }
</script>