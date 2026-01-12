<template>
  <q-page class="flex flex-center column" style="background: #f5f6fa">
    <div class="q-mt-md text-center">
      <div class="text-h2 text-weight-bolder q-mb-md" style="color: #2c3e50; letter-spacing: 4px; font-size: 80px;">
        WELCOME
      </div>
      <div class="text-h5 text-weight-medium" style="color: #7f8c8d; letter-spacing: 1px;">
        Prosper WMS
      </div>
    </div>

    <!-- Restored Lottie Animation -->
    <div class="q-my-lg flex flex-center" style="width: 100%;">
       <lottie-web-cimo ref="lottie_web" style="width: 40%; max-width: 600px;" />
    </div>

    <div class="relative-position q-mb-xl" style="width: 70%; max-width: 1000px;">
      <q-img
        src="statics/warehouse_hero.png"
        style="border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.15);"
      >
        <div class="absolute-top-left q-pa-sm bg-transparent">
           <img src="statics/prosper_logo.png" style="height: 40px; background: rgba(255,255,255,0.9); padding: 5px; border-radius: 4px;" >
        </div>
      </q-img>
    </div>

    <div class="q-pb-lg text-center full-width" style="color: #95a5a6; font-size: 16px;">
      —— &nbsp;&nbsp; Easy Come &nbsp; Easy Go &nbsp; &nbsp;——
    </div>
  </q-page>
</template>

<script>
import LottieWebCimo from 'components/lottie-web-cimo'
import { database } from '../db/database'
import { Platform, LocalStorage, Screen } from 'quasar'

export default {
  name: 'PageIndex',
  components: { LottieWebCimo },
  data () {
    return {
      isEnglish: false,
      cleardata: [],
      height: '',
      width: '100%'
    }
  },
  created: function () {
    LocalStorage.set('menulink', '')
    if (this.$q.localStorage.getItem('lang') === 'en-us') {
      this.isEnglish = true
    } else {
      this.isEnglish = false
    }
  },
  mounted: function () {
    var _this = this
    var page = database.getInstance().get().test
    page.toArray().then(res => {
      if (res.length > 0) {
        this.cleardata = []
        page.each(result => {
          this.cleardata.push(result.id)
        })
        page.bulkDelete(this.cleardata)
        this.cleardata = []
      } else {
        page.add({
          id: 1,
          test: 'next'
        })
      }
    })
    if (Platform.is.electron) {
      _this.height = String(Screen.height) + 'px'
    } else {
      _this.height = Screen.height + '' + 'px'
    }
  }
}
</script>
