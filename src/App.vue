<template>
<!-- <img alt="Vue logo" src="./assets/logo.png"> -->
<HelloWorld msg="Welcome to Your Vue.js App" />
<router-view></router-view>
<!-- <Signup /> -->
</template>

<script>
// import Signup from './components/signup.vue';
// import Signup from './components/signup.vue';
export default {
    name: 'App',
    components: {

        // Signup,
    }
}
</script>

<style>
#app {
    font-family: Avenir, Helvetica, Arial, sans-serif;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    text-align: center;
    color: #2c3e50;
    /* margin-top: 60px; */
}

.logo {
    width: 200px
}

body {
    padding: 0;
    margin: 0;
}

.register input,
.login input,.add input {
    width: 300px;
    height: 40px;
    padding-left: 20px;
    display: block;
    margin-bottom: 30px;
    margin-left: auto;
    margin-right: auto;
    border: 1px solid skyblue
}

.register button,
.login button,.add button {
    width: 320px;
    height: 40px;
    border: 1px solid rgb(5, 94, 130);
    color: #e3b407;
    background-color: rgb(3, 95, 132);
    cursor: pointer;
}
</style>
