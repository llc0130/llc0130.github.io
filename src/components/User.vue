<template>
    <div>
        <h1>{{ msg }}</h1>
        <h3>xingming1:{{ name }}</h3>
        <h3>nianling1:{{ age }}</h3>
        <button @click="printInfo">打印</button>
    </div>
</template>

<script>
export default {
    name:'UserInfo',
    data(){
        return{
            msg:'用户信息',
            name:'zhangsan',
            age:20
        }
    },

    methods:{
        printInfo(){
            console.log(this.name,',',this.age)
        }
    }
}
</script>
