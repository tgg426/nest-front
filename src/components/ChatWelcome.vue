<template>
  <!-- 欢迎页面 -->
  <div class="chat-window">
    <div class="chat-message">
      <img src="../assets/zhanshi.png" alt="" class="display-image" />
      <span class="greeting-title">我是你的家庭医生助手,很高兴见到你！</span>
      <span class="greeting-span">无论你想了解各种疾病的症状、治疗方法，还是关心日常养生，我都能为你提供科学的解答和贴心的建议。</span>
      <span style="padding-top: 15px; color: blue; font-weight: bold"
        >该项目仅为演示，如果你想学习设计该项目开发，添加微信：TYLZ1125；该项目控制大模型只回复与医疗健康疾病相关的问题，至于其他任何问题都会拒绝回答，在你学会后可修改在其他领域，比如法律，学校，企业。
        另外该项目学习上架两个平台，另一个平台比bili优惠100+，点击直达：<a href="https://m.cctalk.com/inst/sw97yrgj" target="_blank">点我直达=></a>
      </span>
      <span style="padding-top: 15px; color: blue; font-weight: bold"> 1.已补充小程序端，小程序端和pc端数据同步 </span>
      <span style="padding-top: 15px; color: blue; font-weight: bold"> 2.已补充多模态功能，可识别报告单，CT片，点击下方体验 </span>
      <span style="padding-top: 15px; color: blue; font-weight: bold"> 3.已新增mcp联网搜索功能， 点击下方体验</span>
    </div>
  </div>
</template>

<script>
// 逻辑层
</script>

<style scoped>
/* 样式层 */
.chat-window {
  width: 100%;
  margin-left: 230px;
  display: flex;
}
.chat-message {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  max-width: 1000px;
  margin: 0 auto;
  padding-bottom: 90px;
}
.display-image {
  width: 280px;
}
.greeting-title {
  font-size: 25px;
  padding-top: 15px;
}
.greeting-span {
  padding-top: 15px;
}
</style>
