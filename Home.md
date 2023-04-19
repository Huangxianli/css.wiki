bfc 块级格式化上下文
https://juejin.cn/post/6844903476774830094
https://blog.csdn.net/weixin_43974265/article/details/115416184

bfc就是css布局的一个概念，是一个区域，一个环境

通俗一点的解释： BFC可以简单的理解为某个元素的css属性，只不过这个属性不能被开发者显示的修改，拥有这个属性的元素对内部元素和外部元素会表现出一些特性

触发BFC的条件
1、根元素，即HTML元素
2、float值不为none
3、overflow的值不为visible
4、display的值为inline-block、table-cell、table-caption
5、position的值为absolute或者fixed