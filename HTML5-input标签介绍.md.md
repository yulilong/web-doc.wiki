## input介绍    

HTML`<input>`元素用于为基于Web的表单创建交互式控件，以便接受来自用户的数据。    

| 题目       | 作用          |
|---------- |:--------------|
| 内容分类    | 流动区域; 内容区域; 交互式内容（如果不是处于隐藏状态）; 列表，可标签，可提交，可重置，与表单相关的元素。 |
| 允许的内容  | 无，这是一个void元素 |
| 标签省略    | 必须有开始标签。在 HTML 中，`<input>`标签没有结束标签。单标签中`/`可省略。在 XHTML 中，`<input>`标签必须被正确地关闭。|       

***注：什么是内容？***   
```
<!-- hello就是内容 -->
<div>hello</div>
<!-- 这个就是内容可以为空的标签 -->
<input type="text">
```



## input的属性介绍   

该元素支持[全局属性](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Global_attributes)，以及以下属性。     

### type   

控件类型的显示。如果这个属性没有指定，默认的类型是 text。可用的值包括：   


<table>
    <tr>
        <th rowspan="2">值班人员</th>
        <th>星期一</th>
        <th>星期二</th>
        <th>星期三</th>
    </tr>
    <tr>
        <td>李强</td>
        <td>张明</td>
        <td>王平</td>
    </tr>
</table>