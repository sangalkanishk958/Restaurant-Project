<template>
<Header/>
<h1>Hello User,Welcome on Add Restaurant page</h1>
<form class="add">
    <input type="text" placeholder="Enter name" v-model="restaurant.name"  name="name">
    <input type="text" placeholder="Enter address" v-model="restaurant.Address"  name="Address">
    <input type="text" placeholder="Enter Contact"   v-model="restaurant.contact"   name="contact">
    <button type="button" v-on:click="addrestaurant">Add new restaurant</button>
</form>
</template>

<script>
import Header from './header.vue';
import axios from 'axios';
export default{
    name:"Add",
    components:{
        Header
    },
    data(){
        return{
            restaurant:{
                name:"",
                Address:"",
                contact:"",
            }
        }
    },
    methods:{
        async addrestaurant()
        {
            console.warn(this.restaurant)
            const result=await axios.post("http://localhost:3000/restaurant",{
                name:this.restaurant.name,
                Address:this.restaurant.Address,
                contact:this.restaurant.contact
            })
            if(result.status==201)
            {
                this.$router.push({name:'Home'});
            }
            console.warn("result",result)
        }
    },
    mounted(){
        let user=localStorage.getItem("user-info");
        if(!user)
    {
        this.$router.push({name:'signup'})
    }
    }
}
</script>
<style>


</style>