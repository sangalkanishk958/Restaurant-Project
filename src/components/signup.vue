<template>
<h3>signup</h3>
<img class="logo" src="../assets/Abstract Chef Cooking Restaurant Free Logo.png" alt="">
<div class="register">
    <input type="text" v-model="name" placeholder="Enter Name">
    <input type="text" v-model="email" placeholder="Enter email">
    <input type="password" v-model="password" placeholder="Enter password">
    <button v-on:click="signup">Sign Up</button>
    <p>
        <router-link to="/login">Login</router-link>
    </p>
</div>
</template>

<script>
import axios from 'axios'
export default {
    name: 'signup',
    data() {
        return {
            name: '',
            email: '',
            password: '',
        }
    },
    methods: {
        async signup() {
            console.warn("signup", this.name, this.email, this.password)
            let result = await axios.post("http://localhost:3000/user", {
                email: this.email,
                name: this.name,
                password: this.password
            });
            console.warn(result);
            if (result.status == 201) {

                localStorage.setItem("user-info", JSON.stringify(result.data))
                this.$router.push({ name: 'Home' })
            }
        }
    },
    mounted()
    {
        let user=localStorage.getItem('user-info');
        if(user){
            this.$router.push({name:'Home'})
        }
    }
}
</script>

<style>

</style>
