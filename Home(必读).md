# 感谢使用阿伟插件集，如有任何问题欢迎反馈[点我反馈](https://github.com/328080339/JsLibs/issues)
### 该插件集中所有插件默认拥有API:**newInstance()**（创建新实例）
例:
```
var autoPage1=require("seajs-autoPage"),
    autoPage2=autoPage1.newInstance();
autoPage1.int();
autoPage2.int();
```
### 插件本身不兼容IE8，如果需要兼容必须引用[fixJsForIE8](https://github.com/328080339/JsLibs/wiki/fixJsForIE8.js(IE8-js%E5%85%BC%E5%AE%B9%E5%8C%85))