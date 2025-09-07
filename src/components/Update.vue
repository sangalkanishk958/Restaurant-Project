<template>
<Header/>
<h1>Hello User,Welcome on Update page</h1>
<form class="add">
<input type="text" placeholder="Enter name" v-model="restaurant.name"  name="name">
<input type="text" placeholder="Enter address" v-model="restaurant.Address"  name="Address">
<input type="text" placeholder="Enter Contact"   v-model="restaurant.contact"   name="contact">
<button type="button" v-on:click="updateRestaurant">Update restaurant</button>
</form>
</template>

<script>
import Header from './header.vue';
import axios from 'axios';
export default{
    name:"Update",
    components:
    {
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
       async updateRestaurant()
        {
            
            const result=await axios.put("http://localhost:3000/restaurant/"+this.$route.params.id,{
                name:this.restaurant.name,
                Address:this.restaurant.Address,
                contact:this.restaurant.contact
            })
            if(result.status==200)
            {
                this.$router.push({name:'Home'});
            }
           
        }
    },
    async mounted()
    {
        let user=localStorage.getItem("user-info");
        if(!user)
    {
        this.$router.push({name:'signup'})
    }
    const result=await axios.get("http://localhost:3000/restaurant/"+this.$route.params.id)
    
    this.restaurant=result.data
    }
}

</script>

<style>


</style>