## http请求 content-type类型

最近遇到post请求的问题 因为之前是使用new Formdata（）的形式来做post表单的提交的，之前自己写的node接收前端的提交是采用json的形式 在提交之前使用JSON.stringfy()进行序列话的操作。
但是现在项目中使用的是fetch（）来做的，当然跟fetch没太大关系，post里面的body需要指定传递文本的格式，然后需要content-type
