# 一、开屏接口

| 方法           | 参数                                                         | 说明                                                         |
| :------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| BannerAdLoader | Context context, BYAdSlot adSlot, BannerAdListener loaderListener | context：需要传入的上下文adSlot：加载广告所需参数，具体见BYAdSlotloaderListener：加载监听，详见BannerAdListener |
| loadAd         |                                                              | 加载广告方法                                                 |

# 二、BYAdSlot

| 方法          | 参数        | 说明                                       |
| :------------ | :---------- | :----------------------------------------- |
| setAdJsonData | String arg1 | 设置广告请求所需json数据，格式参考jsonData |
| setWidth      | int arg1    | 请求广告所需宽度，单位px                   |
| setHeight     | int arg1    | 请求广告所需高度，单位px                   |

# 三、BannerAdListener

| 方法            | 参数                 | 说明             |
| :-------------- | :------------------- | :--------------- |
| onLoadedSuccess | IBannerAd splashAd   | 广告加载成功回调 |
| onLoadedError   | int code, String msg | 广告加载失败回调 |
| onRenderSuccess | IBannerAd splashAd   | 广告渲染成功回调 |
| onRenderError   | int code, String msg | 广告渲染失败回调 |

# 四、广告对象监听InteractionListener

| 方法         | 说明     |
| :----------- | :------- |
| onAdClicked  | 点击回调 |
| onAdExposure | 曝光回调 |
| onAdClosed   | 关闭回调 |

# 五、广告对象接口IBannerAd 

| 方法   | 参数                  | 说明                           |
| ------ | --------------------- | ------------------------------ |
| showAd | ViewGroup adContainer | 展示广告接口，传入广告所需容器 |

代码逻辑

```Java
BYAdSlot adSlot = new BYAdSlot.Builder()
        .setAdJsonData(DataUtil.getBannerData())
        .build();
BannerAdLoader loader = new BannerAdLoader(this, adSlot, new BannerAdListener() {
    @Override
    public void onLoadedSuccess(IBannerAd iBannerAd) {
        LogUtil.d(TAG,"onLoadedSuccess");
    }

    @Override
    public void onLoadedError(int code, String msg) {
        LogUtil.d(TAG,"onLoadedError: code="+code+",msg="+msg);
    }

    @Override
    public void onRenderSuccess(IBannerAd iBannerAd) {
        LogUtil.d(TAG,"onRenderSuccess");
        if (iBannerAd!=null){
            iBannerAd.setInteractionListener(new InteractionListener() {
                @Override
                public void onAdClicked() {
                    LogUtil.d(TAG,"onAdClicked");
                }

                @Override
                public void onAdExposure() {
                    LogUtil.d(TAG,"onAdExposure");
                }

                @Override
                public void onAdClosed() {
                    LogUtil.d(TAG,"onAdClosed");
                }
            });
        }
        if (bannerContainer!=null){
            bannerContainer.removeAllViews();
            iBannerAd.showAd(bannerContainer);
        }
    }

    @Override
    public void onRenderError(int code, String msg) {
        LogUtil.d(TAG,"onRenderError: code="+code+",msg="+msg);
    }
});
loader.loadAd();
```