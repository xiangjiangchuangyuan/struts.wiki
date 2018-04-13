- 引用uri
```
<%@ taglib uri="http://libs.4coder.cn/static/jstl" prefix="s"%>
```

- 使用方式
```
<!-- foreach 循环处理 -->
<s:foreach items="${dataList }" var="data" index="i"></s:foreach>
```
```
<!-- if 条件判断 -->
<s:if test="${manager.manSex == 0 }"></s:if>
```
```
<!-- case 多重条件判断 -->
<s:case>
    <s:when test="${data.verbStatus == -1}">作业未上传</s:when>
    <s:when test="${data.verbStatus == 0}">未评论</s:when>
    <s:else>已发布</s:else>
</s:case>
```
```
<!-- round 截取精度 -->
<s:round value="${price }" digits="2" />
```