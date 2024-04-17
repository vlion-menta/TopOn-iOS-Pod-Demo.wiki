Welcome to the TopOn-iOS-Pod-Demo wiki!
请根据此文档，接入 AnyThinkMentaCustomAdapter。

# AnyThinkMentaCustomAdapter 使用指南
## 1. 在TopOn开发者后台广告平台中添加自定义广告平台
1. 填写广告平台名称并指定该广告平台所属的账号
2. 填写自定义广告平台各个广告类型的Adapter类名（您需要根据TopOn提供的接入规范自行实现自定义广告平台的Adapter类。Adapter类名由您自行定义）
3. 针对自定义广告平台不支持的广告类型可以不填写相应的类名
![image](https://github.com/vlion-menta/TopOn-iOS-Pod-Demo/assets/14258352/1f1d160a-5b44-492e-b12e-f85ce30d3fe6)

## 2. 添加自定义广告平台的广告源
您可以在TopOn后台的聚合管理和广告平台页面添加自定义广告平台的广告源。
1. 在添加自定义广告平台的广告源时，需要填写该广告源的参数。
2. 广告源的参数将通过TopOn SDK传递给自定义广告平台的Adapter使用。
3. 建议参数中包含自定义广告平台 SDK需要的全部参数，如App ID、Unit ID等。
4. 广告源的参数必须符合json格式
5. 自定义广告平台的广告源暂不支持自动价格 
*重要说明* 广告源参数采用JSON strings类型下发给Adapter。为防止XSS攻击，会将JSON strings中的特殊字符转义后输出，如:“<”、”>” 以及 “&”会被转义为 “\u003c”、”\u003e” 和 “\u0026”，建议开发者在实现Adapter代码时将转义字符进行还原。
![image](https://github.com/vlion-menta/TopOn-iOS-Pod-Demo/assets/14258352/65184318-8694-4c60-b07f-be50d5b6fcc1)

## 3. 在项目中导入 AnyThinkMentaCustomAdapter
```
pod 'AnyThinkMentaCustomAdapter',  '5.20.15'
```
## 4. Menta 参数
json内容为测试参数，上线请及时替换为正确的value值。
### 1. Banner
类名：  
AnyThinkMentaBannerAdapter  
测试参数：  
```
{"width":"300","height":"150","appKey":"11c1a2fda74fc3243fc935368aae3e5d","slotID":"P0406","appid":"A0049"}
```
### 2. Interstitial
类名：  
AnyThinkMentaInterstitialAdapter  
测试参数：  
```
{"slotID":"P0290","appid":"A0049","width":"300","height":"150","appKey":"11c1a2fda74fc3243fc935368aae3e5d"}
```
### 3. Native
类名：    
AnyThinkMentaNativeAdapter    
测试参数：  
根据isExpressAd区分是模版渲染还是自渲染
```
{"isExpressAd":"1","appid":"A0049","appKey":"11c1a2fda74fc3243fc935368aae3e5d","slotID":"P0299"}
```
### 4. RewardedVideo
类名：  
AnyThinkMentaRewardedVideoAdapter   
测试参数：
```
{"appKey":"11c1a2fda74fc3243fc935368aae3e5d","slotID":"P0147","appid":"A0049"}
```
### 5. Splash
类名：  
AnyThinkMentaSplashAdapter  
测试参数：
```
{"appid":"A0049","appKey":"11c1a2fda74fc3243fc935368aae3e5d","slotID":"P0498"}
```




