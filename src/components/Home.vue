<template>
<Header></Header>
<h1>Hello {{name}},welcome on the home page</h1>
<table border="1">
    <tr>
        <td>Id</td>
        <td>Name</td>
        <td>Address</td>
        <td>Contact</td>
        <td>Actions</td>
    </tr>
    <tr v-for="item in restaurants" :key="item.id">
        <td>{{ item.id }}</td>
        <td>{{ item.name }}</td>
        <td>{{ item.Address }}</td>
        <td>{{ item.contact }}</td>
        <td>
            <router-link :to="'/update/'+item.id">Update</router-link>
            <button v-on:click="deleteRestaurant(item.id)">Delete</button>
        </td>
    </tr>
</table>
</template>

<script>
import axios from 'axios';
import Header from './header.vue';
export default {
    name: "Home",
    data() {
        return {
            name: '',
            restaurants: [],
        }
    },
    components: {
        Header,
    },
    methods: {
        async deleteRestaurant(id) {
            let result = await axios.delete("http://localhost:3000/restaurant/" + id);
            if (result.status == 200) {
                this.loadData()
            }
        },
        async loadData() {
            let user = localStorage.getItem('user-info');
            this.name = JSON.parse(user).name
            if (!user) {
                this.$router.push({ name: 'signup' })
            }
            let result = await axios.get('http://localhost:3000/restaurant')
            console.warn(result)
            this.restaurants = result.data
        }
    },
    mounted() {
        this.loadData()
    }
};
</script>

<style>
td {
    width: 160px;
    height: 40px;
}
</style>
