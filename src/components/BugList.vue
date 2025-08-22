<template>
  <table>
  <thead>
    <tr>
      <th class="c1">全选 <input type="checkbox"></th>
      <th>bug描述</th>
      <th class="c2">操作</th>
    </tr>
  </thead>
  <tbody>
    <BugItem v-for="bug of bugList" :key="bug.id" :dada="bug"></BugItem>
  </tbody>
</table>
</template>

<script>
import BugItem from './BugItem.vue';
export default {
name:'BugList',
props:['bugList'],
components:{
    BugItem
}
}
</script>

<style scoped>

</style>