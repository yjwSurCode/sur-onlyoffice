<template>
    <div class="onlyoffice-test" style="height:100%;  " >
        <!-- <onlyoffice  :config="config" :documentServerUrl="'https://test.xuandou.vip:126'" /> -->
        <onlyoffice  :config="config" documentServerUrl="https://test.xuandou.vip:126"   />
    </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import onlyoffice from './package/onlyoffice.vue'

const config = ref({
      document: {
      fileType: 'docx',
      title: 'Demo.docx',
    //   url: 'https://badges-1302420147.cos.ap-shanghai.myqcloud.com/test1.docx',
      url: 'https://qiniu2.xuandou.vip/%E5%AD%A6%E9%BE%84%E6%AE%B5%E9%A2%86%E5%9F%9F%E6%96%87%E4%BB%B6/%E7%A7%91%E5%AD%A6.docx',
      key: '',
    },
    // documentType: 'word',
    // editorConfig: {
    //   lang: 'zh-CN',
    //   callbackUrl: 'https://test.xuandou.vip:126' + '/admin-api/onlyoffice/callback',
    //   customization: {
    //     chat: false,
    //     features: {
    //       spellcheck: false,
    //     },
    //   },
    //   user: { id: 1, name: '123' },
    // },
    // events: {
    //   onDocumentStateChange: () => {
    //     console.log('onDocumentStateChange');
    //   },
    //   onAppReady: () => {
    //     console.log('onAppReady');
    //   },
    //   onError: (error: any) => {
    //     console.log('onError', error);
    //   },
    // },
  });

</script>