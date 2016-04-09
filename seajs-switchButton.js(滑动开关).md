### 说明:漂亮的滑动开关
### api:
    int({
        name:按钮名称,
        parentNode:按钮所在容器(node),
        isOn:是否默认打开(默认:false),
         //按钮状态发生改变的回调
        onChange:function(state){
             //state:按钮是否打开(true/false)
        }
 
    })