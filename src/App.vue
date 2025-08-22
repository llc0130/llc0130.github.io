<template>
  <div>
    <BugHeader :saveBugCallback="saveBugCallback"></BugHeader>
    <BugList :bugList="bugList"></BugList>
    <BugFooter></BugFooter>
  </div>
</template>

<script>
import BugFooter from './components/BugFooter.vue';
import BugList from './components/BugList.vue';
import BugHeader from './components/BugHeader.vue'; // 确保路径和文件名正确

export default {
  name: 'App',
  data(){
  return{
bugList : [
  { id: '001', desc: 'BUG描述信息1', resolved: false },
  { id: '002', desc: 'BUG描述信息2', resolved: true },
  { id: '003', desc: 'BUG描述信息3', resolved: false }
]
  }
},
methods: {
  // 保存bug对象的回调方法
  saveBugCallback(bug) {
    this.bugList.unshift(bug)
  }
},
  components: {
    BugFooter,
    BugList,
    BugHeader
  }
}
</script>