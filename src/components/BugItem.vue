<template>
 <tr>
      <td><input type="checkbox" :checked="dada.resolved" @change="modifResolved"></td>
      <td>{{ dada.desc }}</td>
      <td><button class="small red button">删除</button></td>
    </tr>
</template>

<script>
export default {
name:'BugItem',
props:['dada'],
methods:{
  modifResolved(){

  }
}
}
</script>

<style scoped>

</style>