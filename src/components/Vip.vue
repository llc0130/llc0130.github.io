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
    name:'VipInfo',
    data(){
        return{
            msg:'huiyuan信息',
            name:'lisi',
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
