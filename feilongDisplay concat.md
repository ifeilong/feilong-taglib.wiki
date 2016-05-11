HTTP Concat
http concat (cssjs合并及version控制) taglib篇 v1.5.0


目录
1 描述(Description):	3
2 参数(Parameters):	5
3 关于block 块:	7
3.1 示例:	7
3.2 要典:	8
4 配置文件:	9
4.1 关于配置文件区分多环境	9
4.2 文件内容:	11
4.3 合并开关	12
4.4 规范js/css输出	13
5 最佳实践	14
5.1 数量过多,报错	14
5.2 css合并最佳实践	15
5.3 kindeditor js合并出错	16


 
# 1 描述(Description):
 HttpConcatTag一个jsp版本的 "css/js合并以及版本控制"的自定义标签 
她能
a.	生成的js/css链接,支持js/css http concat形式,可以很好的和tengine/apache mod_concat 协调工作
遵循Yahoo!前端优化准则第一条：减少HTTP请求发送次数
 		如果开启 合并开关(见附录1),生成的连接,
•	以两个问号(??)激活combo
•	多文件之间用半角逗号(,)分开
•	用一个?来便是时间戳
b.	支持版本控制
c.	简化js,css写法,统一js/css输出的格式,避免手写出错,或者不符合html规范
 
 
示例1:

```XML
<feilongDisplay:httpConcat type="css" version="${version_js}">
	js/payment/memberAddress.css
js/payment/order.css
</feilongDisplay:httpConcat>
```

 
渲染结果:
```XML
<link rel="stylesheet" type="text/css" media="screen" href="??js/payment/memberAddress.css,js/payment/order.css?20140514" />
```
 
 
 
# 2 参数(Parameters):
 
参数	|说明	|类型	|Since	|默认值	|required|示例
:---- | :---------|:---- | :---------| :---------| :---------| :---------
type	|资源类型, 可用值 js或者css, 忽视大小写|	String	|1.0	|无	|true|js
version	|版本号,不建议直接使用时间戳,容易被黑客CDN攻击,建议使用md5参数或者随机数|	String	|1.0	|无	|true|j16b3adc77c0d3e9df617d3178fe43445
domain	|域名,某些商城有子域名|	String	|1.0	|无	|false|http://image.nikestore.com.cn ,也可以写成 http://image.nikestore.com.cn/ (最后带/)
root	|目录|	String	|1.0	|无	|false|设置root为'/script' 会拼成http://staging.nikestore.com.cn/script/??jquery/jquery-1.4.2.min.js?16b3adc77c0d3e9df617d3178fe43445
httpConcatSupport	|是否支持 http concat(如果设置这个参数,本次渲染,将会覆盖全局变量).|	Boolean	|1.0.7.1	|无	|false|true
 
 
# 3 关于block 块:
## 3.1 示例: 

```XML
<feilongDisplay:httpConcat type="js" domain="${staticbase}/" version="${version_js}">
<%-- 注意js 加载顺序,有依赖关系	--%>
	scripts/pdp/pdp-common.js
	scripts/pdp/sub_salesProperties.js

	<%-- 
		sub-*.jsp里面不放 js,统一在主页面进行加载
		非核心js放下方 ,这样核心内容能优先加载
		-- by feilong 
	--%>
	scripts/pdp/sub_sns.js
	
	<%-- handlebars--%>
	scripts/util/handlebars/handlebars-v3.0.3.js
	<%-- 图片延迟加载 --%>
	scripts/plugins/jquery.lazyLoad.js
</feilongDisplay:httpConcat> 
```

## 3.2 要典: 
1.	每行一个css/js元素
2.	block里面的元素要一致,暂不支持css和js混写
3.	每行开头结尾可以有空格 tab,程序会自动去除
4.	可以有重复元素(不建议),程序会自动去重,
5.	按照书写的顺序,进行拼接
6.	可以有空白行,程序会自动忽视空白行
7.	只有一条,不会使用concat,直接输出原生链接
8.	可以写注释,但只支持JSP 的注释格式 <%--xxx --%>,不可使用HTML注释 <!---->

 关于JSP注释,详见:http://roseindia.net/jsp/simple-jsp-example/comment.shtml
 
# 4 配置文件:
文件路径 默认读取config/httpconcat.properties

![文件路径 默认读取config/httpconcat.properties](image/concat/1.png "文件路径 默认读取config/httpconcat.properties")
 
 
 
## 4.1 关于配置文件区分多环境
项目区分多环境是大部分项目的共有特征, 文件存放方式可能是以下情况
 
![文件存放方式可能是以下情况](image/concat/2.png "文件存放方式可能是以下情况")

该情况下, 需要在maven install期间,使用插件将文件自动移动到 config目录下面
参见代码片段:

![参见代码片段](image/concat/3.png "参见代码片段")

  
## 4.2 文件内容:

```XML
	#是否支持httpconcat
	httpconcat.support=true
	
	httpconcat.template.css=<link rel="stylesheet" type="text/css" media="screen" href="{0}" />\n
	httpconcat.template.js=<script type="text/javascript" src="{0}"></script>\n
	
	#设置缓存是否开启
	httpconcat.defaultCacheEnable=true
	
	#cache size 限制,仅当 {@link #DEFAULT_CACHEENABLE}开启生效, 当cache数达到 {@link #DEFAULT_CACHESIZELIMIT},将不会再缓存结果
	#经过测试
	#<ul>
	#<li>300000 size cache占用 内存 :87.43KB(非精准)</li>
	#<li>304850 size cache占用 内存 :87.43KB(非精准)</li>
	#<li>400000 size cache占用 内存 :8.36MB(非精准)</li>
	#</ul>
	#
	#对于一个正式项目而言,http concat的cache, size极限大小会是 <blockquote><i>页面总数(P)*页面concat标签数(C)*i18N数(I)*版本号(V)</i></blockquote><br>
	#如果一个项目 页面有1000个,每个页面有5个concat块,一共有5种国际化语言,如果应用重启前支持5次版本更新,那么计算公式会是 <blockquote><i>1000*5*5*5=50000</i></blockquote>
	#<b>注意:此公式中的页面总数是指,VM/JSP的数量,除非参数不同导致VM/JSP渲染的JS也不同,另当别论</b>
	httpconcat.defaultCacheSizeLimit=300000

```

 
## 4.3 合并开关
 httpconcatSupport 用来全局控制 是否使用 http concat
开发环境或者没有tengine/ apache mod_concat 等环境的可以把这个参数设置为false, 这样生成的均为原生的 css 或者js 链接
 
 
## 4.4 规范js/css输出

 在没有使用 concat标签的时候, 大家都是手写链接,比如
 
![会出现写法不统一](image/concat/4.png "会出现写法不统一")

会出现写法不统一, 比如有人不写 type="text/css", 有人script标签关闭,使用 xxxx.js"/>

有人多写了</script>
 
![有人多写了</script>](image/concat/5.png "有人多写了</script>")
 
等等不一而足
 
concat 使用统一的配置模板, 详见 配置文件部分,生成的链接 统一整齐
如果是mobile项目, 可以自定义模板,以便支持手持等设备
 
 
# 5 最佳实践

## 5.1 数量过多,报错
 
```XML
http://s.mp2.com/??static/public/js/jquery.jqzoom-core.js,static/public/js/jquery.json-2.4.js,static/marketplace/js/item/memberFavorite.js,static/marketplace/js/buyNow/addShoppingCart.js,static/marketplace/messages/messageDetail_en_US.js,static/marketplace/js/item/itemPDPDetail.js,static/marketplace/js/item/itemPDPDetail_subData.js,static/marketplace/js/item/itemPDPDetail_paging.js,static/public/js/cascading/jquery.cascading.data.js,static/public/js/cascading/jquery.cascading.js,static/marketplace/js/item/youMayLikeItemForPDP.js,static/livechat/js/livechat.js,static/trade/js/tradeFeedbacks/rating.js,static/public/components/faceBook/faceBookInit.js,static/member/messages/message_dialogSignIn_en_US.js?16b3adc77c0d3e9df617d3178fe43445
```

提示 400 Bad request

![提示 400 Bad request](image/concat/6.png "提示 400 Bad request")
 
原因:   tengine 默认文件连接最大值 是 10
 
可以通过配置  concat_max_files 来更改 

默认: concat_max_files 10

上下文: http, server, location

定义最大能接受的文件数量。 

由此也可以看出,在文件数量上,如果文件多,尽量分成两个或者多个链接,也不建议一个页面上有过多的js 

## 5.2 css合并最佳实践

```XML
<feilongDisplay:httpConcat type="css" domain="${staticbase}/" version="${version_css}" root="/static/public/css"">
default.css
font.css
loxia_table.css
</feilongDisplay:httpConcat>
```		

```XML
<feilongDisplay:httpConcat type="css" domain="${staticbase}/" version="${version_css}" root="/static/ "">
managementsystem/css/op.css
</feilongDisplay:httpConcat>
```		

建议只合并同目录的css, 不同目录的css不建议合并
避免合并带来的相对路径图片样式问题
 
 
## 5.3 kindeditor js合并出错
有些插件不能参与js 合并,比如原代码

![原代码](image/concat/7.png "原代码")
 
但是测试环境,tengine下,富文本编辑器出不来

![富文本编辑器出不来](image/concat/8.png "富文本编辑器出不来")
 
路径里面会自动增加 一个default.css

![路径里面会自动增加 一个default.css](image/concat/9.png "路径里面会自动增加 一个default.css")

 
看了下 kindeditor-all.js,js记载的时候 会自动加载两个css

![会自动加载两个css](image/concat/10.png "会自动加载两个css")
 
因此 富文本编辑器 这样的插件,不要参与合并,单独起来
更改成 

![不要参与合并,单独起来](image/concat/11.png "不要参与合并,单独起来")
 
两个文件单独引用,合并引用会仍然会加载不了css,kindeditor语言包依赖于 kindeditor.js ,由于可能自定义的js会操作kindeditor对象, 尽量将kindeditor依赖引用在前

这么一来也可以看出,不管是css还是js尽量按照同目录合并,不同目录不合并的原则,可以减少很多麻烦
