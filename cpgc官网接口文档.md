##  返回码含义
* code：   msg
* 0：       请求异常
* 1：       请求成功
* 2：       用户未登陆
* 3：       用户或者密码错误
* 4：       参数校验错误


## 首页接口详情（不需要校验用户是否登录）
###  1.接口描述：官网主页轮播图

接口地址：	/homePage/picture

HTTP请求方式：	GET

返回格式：	JSON

请求参数： 无

返回json格式示例：

{"code":1,
"msg":"请求成功",
"data":[{"id":"2","status":0,"createTime":"2019-11-06 18:35:59","rid":"585cbc9e4da6496194ce6bfc71cb29a9","uri":"\\ccab0c8d7b16483e97b0d1ada521102a.jpg","type":2,"order":0},{"id":"2","status":0,"createTime":"2019-11-06 18:35:59","rid":"585cbc9e4da6496194ce6bfc71cb29a9","uri":"\\ccab0c8d7b16483e97b0d1ada521102a.jpg","type":2,"order":0}]
}


###  2.接口描述：官网主页视频

接口地址：	/homePage/video

HTTP请求方式：	GET

请求参数： 无

返回格式：	JSON

返回json格式示例：

{"code":1,
"msg":"请求成功",
"data":[{"id":"2","status":0,"createTime":"2019-11-06 18:35:59","rid":"585cbc9e4da6496194ce6bfc71cb29a9","uri":"\\ccab0c8d7b16483e97b0d1ada521102a.jpg","type":2,"order":0},{"id":"2","status":0,"createTime":"2019-11-06 18:35:59","rid":"585cbc9e4da6496194ce6bfc71cb29a9","uri":"\\ccab0c8d7b16483e97b0d1ada521102a.jpg","type":2,"order":0}]
}


###  3.接口描述：官网新闻

接口地址：	/homePage/news

HTTP请求方式：	GET

请求参数： 无

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":[{"id":"2","status":1,"createTime":"2019-11-06 19:28:21","title":"test","author":null,"rid":"e110e93d08cd4bb8858f378fd0662005","abstracts":null,"content":"我去","uri":"\\3401d58595a84332a8dab5a79ab65b0b.jpg"}]}

###  4.接口描述：通过id查询该新闻

接口地址：	/homePage/news/{id}

HTTP请求方式：	GET

请求参数：无（id通过restful风格，拼接在url的/{id}）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"id":"1","status":0,"createTime":"2019-11-06 19:23:27","title":"test","author":null,"rid":"dc620bb398ee44aaa1b82b02b9a8ea6e","abstracts":null,"content":"我去","uri":"\\c6d547b26ab84c98acbd150ecb7631d2.jpg"}}

###  5.接口描述：提交联系人信息

接口地址：	/homePage/contact

HTTP请求方式：	POST

请求参数： name：名字，email：邮件，phone：手机，content：内容

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}

###  6.接口描述：菜单信息

接口地址：	/homePage/menu

HTTP请求方式：	GET

请求参数： 无

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":[{"id":"1","status":0,"createTime":"2019-11-13 15:07:11","name":"首页","uri":"/index.html","parentid":null,"content":null,"subMenus":[]},{"id":"2","status":0,"createTime":"2019-11-13 15:07:11","name":"关于我们","uri":"/about.html","parentid":null,"content":null,"subMenus":[{"id":"9","status":0,"createTime":"2019-11-13 15:07:11","name":"公司背景","uri":null,"parentid":"2","content":null,"subMenus":null},{"id":"10","status":0,"createTime":"2019-11-13 15:07:11","name":"入园企业","uri":null,"parentid":"2","content":null,"subMenus":null},{"id":"11","status":0,"createTime":"2019-11-13 15:07:11","name":"人力资源","uri":null,"parentid":"2","content":null,"subMenus":null}]},{"id":"3","status":0,"createTime":"2019-11-13 15:07:11","name":"泰国投资环境","uri":"/investment.html","parentid":null,"content":null,"subMenus":[{"id":"12","status":0,"createTime":"2019-11-13 15:07:11","name":"泰国概况","uri":null,"parentid":"3","content":null,"subMenus":null},{"id":"13","status":0,"createTime":"2019-11-13 15:07:11","name":"泰国投资优势","uri":null,"parentid":"3","content":null,"subMenus":null},{"id":"14","status":0,"createTime":"2019-11-13 15:07:11","name":"投资优惠政策","uri":null,"parentid":"3","content":null,"subMenus":null},{"id":"15","status":0,"createTime":"2019-11-13 15:07:11","name":"目标产业","uri":null,"parentid":"3","content":null,"subMenus":null}]},{"id":"4","status":0,"createTime":"2019-11-13 15:07:11","name":"工业园概况","uri":"/overview.html","parentid":null,"content":null,"subMenus":[{"id":"16","status":0,"createTime":"2019-11-13 15:07:11","name":"地理位置","uri":null,"parentid":"4","content":null,"subMenus":null},{"id":"17","status":0,"createTime":"2019-11-13 15:07:11","name":"地块信息","uri":null,"parentid":"4","content":null,"subMenus":null},{"id":"18","status":0,"createTime":"2019-11-13 15:07:11","name":"基础设施","uri":null,"parentid":"4","content":null,"subMenus":null},{"id":"19","status":0,"createTime":"2019-11-13 15:07:11","name":"园区视频","uri":null,"parentid":"4","content":null,"subMenus":null}]},{"id":"5","status":0,"createTime":"2019-11-13 15:07:11","name":"入园指南","uri":"/guide.html","parentid":null,"content":null,"subMenus":[{"id":"20","status":0,"createTime":"2019-11-13 15:07:11","name":"投资服务","uri":null,"parentid":"5","content":null,"subMenus":null},{"id":"21","status":0,"createTime":"2019-11-13 15:07:11","name":"入驻方式","uri":null,"parentid":"5","content":null,"subMenus":null}]},{"id":"6","status":0,"createTime":"2019-11-13 15:07:11","name":"新闻中心","uri":"/news.html","parentid":null,"content":null,"subMenus":[{"id":"22","status":0,"createTime":"2019-11-13 15:07:11","name":"园区新闻","uri":null,"parentid":"6","content":null,"subMenus":null},{"id":"23","status":0,"createTime":"2019-11-13 15:07:11","name":"社会责任","uri":null,"parentid":"6","content":null,"subMenus":null}]},{"id":"7","status":0,"createTime":"2019-11-13 15:07:11","name":"联系我们","uri":"/contact.html","parentid":null,"content":null,"subMenus":[]},{"id":"8","status":0,"createTime":"2019-11-13 15:07:11","name":"英文网站","uri":"http://www.cg-corp.com","parentid":null,"content":null,"subMenus":[]}]}


## 内容管理系统接口详情（除了登录接口，其他都需要校验用户是否登录，code = 3，表示未登录，前端跳转到登录页面）

###  1.接口描述：新增或者修改首页资源

接口地址：	/backend/homePageResource

HTTP请求方式：	POST

请求参数： id: 资源id（新增无，修改有），type：类型（1，图片；2，视频；3，文档），order：顺序（该资源的位置），rid：资源id

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}

###  2.接口描述：通过id查询该首页资源

接口地址：	/backend/homePageResource/{id}

HTTP请求方式：	GET

请求参数：无（id通过restful风格，拼接在url的/{id}）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"id":"1","status":0,"createTime":"2019-11-06 18:34:32","rid":"1c40cbc03a4e4ac79d5b50f1a7b65201","uri":"\\5ea10a62278b440baeb0e28f1d71f37b.jpg","type":2,"order":0}}

###  3.接口描述：通过id删除该首页资源

接口地址：	/backend/homePageResource/{id}

HTTP请求方式：	DELETE

请求参数：无（id通过restful风格，拼接在url的/{id}）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}

###  4.接口描述：首页资源列表

接口地址：	/backend/homePageResource

HTTP请求方式：	GET

请求参数：pageNum：第几页，pageSize：页大小，start：开始时间（2019-11-01），end：结束时间（2019-11-02），type：类型（1，图片；2，视频；3，文档）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"pageNum":2,"pageSize":1,"offset":1,"totalNum":2,"totalSize":2,"result":[{"id":"1","status":0,"createTime":"2019-11-06 18:34:32","rid":"1c40cbc03a4e4ac79d5b50f1a7b65201","uri":"\\5ea10a62278b440baeb0e28f1d71f37b.jpg","type":2,"order":0}]}}

###  5.接口描述：新增或者修改用户

接口地址：	/backend/user

HTTP请求方式：	POST

请求参数： name：用户名，password：密码

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}

###  6.接口描述：通过name查询该用户（用于检查是否重名）

接口地址：	/backend/user/{name}

HTTP请求方式：	GET

请求参数：无（name通过restful风格，拼接在url的/{name}）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"id":null,"status":0,"createTime":"2019-11-06 16:45:36","name":"admin","password":"96e79218965eb72c92a549dd5a330112","role":0}}

###  7.接口描述：通过name删除该用户

接口地址：	/backend/user/{name}

HTTP请求方式：	DELETE

请求参数：无（name通过restful风格，拼接在url的/{name}）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}

###  8.接口描述：用户列表

接口地址：	/backend/user

HTTP请求方式：	GET

请求参数：无

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":[{"id":null,"status":0,"createTime":"2019-11-06 16:51:07","name":"test1","password":"e10adc3949ba59abbe56e057f20f883e","role":1}]}


###  9.接口描述：新增或者修改新闻

接口地址：	/backend/news

HTTP请求方式：	POST

请求参数： id: 资源id（新增无，修改有），title：标题，author：作者，abstracts：摘要，content：内容（富文本），status：状态（0，未发布；1，已发布），rid：资源id

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}

###  10.接口描述：通过id查询该新闻

接口地址：	/backend/news/{id}

HTTP请求方式：	GET

请求参数：无（id通过restful风格，拼接在url的/{id}）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"id":"1","status":0,"createTime":"2019-11-06 19:23:27","title":"test","author":null,"rid":"dc620bb398ee44aaa1b82b02b9a8ea6e","abstracts":null,"content":"我去","uri":"\\c6d547b26ab84c98acbd150ecb7631d2.jpg"}}

###  11.接口描述：通过id删除该新闻

接口地址：	/backend/news/{id}

HTTP请求方式：	DELETE

请求参数：无（id通过restful风格，拼接在url的/{id}）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}

###  12.接口描述：新闻列表

接口地址：	/backend/news

HTTP请求方式：	GET

请求参数：pageNum：第几页，pageSize：页大小，start：开始时间（2019-11-01），end：结束时间（2019-11-02）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"pageNum":2,"pageSize":1,"offset":1,"totalNum":2,"totalSize":2,"result":[{"id":"1","status":0,"createTime":"2019-11-06 19:23:27","title":"test","author":null,"rid":"dc620bb398ee44aaa1b82b02b9a8ea6e","abstracts":null,"content":"我去","uri":"\\c6d547b26ab84c98acbd150ecb7631d2.jpg"}]}}

###  13.接口描述：发布或者取消发布新闻

接口地址：	/backend/news/{id}/{status}

HTTP请求方式：	POST

请求参数： id: 资源id，status：状态（0，未发布；1，已发布）。注意：restful风格，拼接在url

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}

###  14.接口描述：用户登录（不需要登录校验，登录成功之后根据返回的角色显示菜单。role（0，admin；1，普通用户））

接口地址：	/backend/login

HTTP请求方式：	POST

请求参数： name：用户名，password：密码

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"id":null,"status":0,"createTime":"2019-11-06 16:51:07","name":"test1","password":"e10adc3949ba59abbe56e057f20f883e","role":1}}

###  15.接口描述：用户登出

接口地址：	/backend/logout

HTTP请求方式：	POST

请求参数：无

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}


###  16.接口描述：联系人列表

接口地址：	/backend/contact

HTTP请求方式：	GET

请求参数：pageNum：第几页，pageSize：页大小，start：开始时间（2019-11-01），end：结束时间（2019-11-02）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"pageNum":2,"pageSize":1,"offset":1,"totalNum":4,"totalSize":4,"result":[{"id":"3","status":0,"createTime":"2019-11-07 15:53:47","name":"test1","email":"2872869434@qq.com","phone":null,"content":"哈哈"}]}}

###  17.接口描述：菜单列表（可以后台设置内容）

接口地址：	/backend/menu

HTTP请求方式：	GET

请求参数：无

返回格式：JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":[{"id":"9","status":0,"createTime":"2019-11-12 19:15:01","name":"公司背景","uri":null,"parentid":"2","content":null,"subMenus":null},{"id":"10","status":0,"createTime":"2019-11-12 19:15:01","name":"入园企业","uri":null,"parentid":"2","content":"哈哈","subMenus":null},{"id":"11","status":0,"createTime":"2019-11-12 19:15:01","name":"人力资源","uri":null,"parentid":"2","content":null,"subMenus":null},{"id":"12","status":0,"createTime":"2019-11-12 19:15:01","name":"泰国概况","uri":null,"parentid":"3","content":null,"subMenus":null},{"id":"13","status":0,"createTime":"2019-11-12 19:15:01","name":"泰国投资优势","uri":null,"parentid":"3","content":null,"subMenus":null},{"id":"14","status":0,"createTime":"2019-11-12 19:15:02","name":"投资优惠政策","uri":null,"parentid":"3","content":null,"subMenus":null},{"id":"15","status":0,"createTime":"2019-11-12 19:15:02","name":"目标产业","uri":null,"parentid":"3","content":null,"subMenus":null},{"id":"16","status":0,"createTime":"2019-11-12 19:15:02","name":"地理位置","uri":null,"parentid":"4","content":null,"subMenus":null},{"id":"17","status":0,"createTime":"2019-11-12 19:15:02","name":"地块信息","uri":null,"parentid":"4","content":null,"subMenus":null},{"id":"18","status":0,"createTime":"2019-11-12 19:15:02","name":"基础设施","uri":null,"parentid":"4","content":null,"subMenus":null},{"id":"19","status":0,"createTime":"2019-11-12 19:15:02","name":"园区视频","uri":null,"parentid":"4","content":null,"subMenus":null},{"id":"20","status":0,"createTime":"2019-11-12 19:15:02","name":"投资服务","uri":null,"parentid":"5","content":null,"subMenus":null},{"id":"21","status":0,"createTime":"2019-11-12 19:15:02","name":"入驻方式","uri":null,"parentid":"5","content":null,"subMenus":null},{"id":"22","status":0,"createTime":"2019-11-12 19:15:02","name":"园区新闻","uri":null,"parentid":"6","content":null,"subMenus":null},{"id":"23","status":0,"createTime":"2019-11-12 19:15:02","name":"社会责任","uri":null,"parentid":"6","content":"<html>哈哈</html>","subMenus":null}]}


###  18.接口描述：通过id获取单个菜单信息

接口地址：	/backend/menu/{id}

HTTP请求方式：	GET

请求参数：请求参数：无（id通过restful风格，拼接在url的/{id}）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"id":"22","status":0,"createTime":"2019-11-12 19:15:02","name":"园区新闻","uri":null,"parentid":"6","content":null,"subMenus":null}}

###  19.接口描述：上传资源

接口地址：	/backend/resource

HTTP请求方式：	POST

请求参数：MultipartFile：上传的文件资源

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":{"id":"58f745fd16e9488eb8e27b02f4acb3f6","status":0,"createTime":null,"name":"haha.jpg","uri":"\\481928726ecb433887f0b532f3ec38ea.jpg"}}

###  20.接口描述：设置菜单内容（富文本保存提交）

接口地址：	/backend/menu

HTTP请求方式：	POST

请求参数：id：菜单id, content:内容（富文本）

返回格式：	JSON

返回json格式示例：

{"code":1,"msg":"请求成功","data":1}