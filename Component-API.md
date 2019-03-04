
## 组件属性
|属性名称|说名|类型|默认值|
| :- | :- | :- | :- |
|auto-upload|是否自动上传|Boolean|false|
|multiple|是否可以选择多个文件|Boolean|false|
|url|上传地址|String|无(必传项)|
|max-threads|最大同时上传进程数|Number|3|
|name|上传到服务器的参数名称|String|"file"|
|accept|文件选择框允许的文件类型,该属性会用于html的input[type='file']上|String|*|
|filter|文件过滤器,可以是一个正则表达式或者一个函数,当函数返回值为true时,表示通过过滤,函数可以使用的参数为file: File|RegExp, Function|()=>()=>true|
|chunk-size|分块大小|Number|0(为0时不分块)|
## 组件事件
|事件名称|说明|回调参数|参数说明|
| :- | :- | :- | :- |
|add|添加文件事件|(fileItem: FileItem)|被添加的文件项|
|change|文件改变事件|(files[]: Files[])|所有的文件项|
|complete|所有文件上传完成|无|无|
|progress|整体进度改变时发生|progress: Number|当前总进度|
|item-progress|文件上传进度改变事件|(fileItem: FileItem,p)|fileItem: 产生进度改变的文件,p: 进度信息|
|item-success|文件上传成功事件|(fileItem: FileItem,response: Response)|上传成功的文件项,服务器响应|
|item-cancel|文件取消上传事件|(fileItem: FileItem)|取消的文件项|
|item-error|文件上传错误事件|(fileItem: FileItem,error:Error)|错误的文件项,错误信息|
|item-complete|文件上传完成（无论成功还是失败都会引发该事件）|(fileItem: FileItem)|完成的文件项|
## 实例方法
|方法名称|说明|
|:-|:-|
|uploadAll()|将所有文件添加到上传队列并启动上传|
|cancelAll()|取消上传|
## FileItem属性
|属性名称|类型|属性说明|
| :- | :- | :-|
|id|String|一个只读属性,文件上传前的唯一识别符,在后来的版本中可能修改为文件hash值,可用于循环中的v-for :key标记|
|file|File|文件信息|
|progress|Number|文件上传进度,0-100之间的数值|`
|state|String|文件的状态,分别是new,runnable,running,blocked(保留),dead.我们不应该在自己的代码中修改该状态|
## FileItem方法
|方法名称|说明|
|:-|:-|
|fileItem.upload()|将文件项加入上传队列,加入队列的文件可能不会立即上传|
|fileItem.cancel()|取消上传,取消在队列中的项（包括未开始上传和上传中的文件）,并将文件从files中移除.已经上传的文件不可取消.在非分块模式下取消上传中的文件会导致上传项抛出异常,并引发on-item-error事件|