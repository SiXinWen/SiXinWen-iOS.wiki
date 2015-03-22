Welcome to the SiXinWen-iOS wiki!

<table>
<tbody>
<tr><td>用况名称</td><td>用户启动客户端并连接服务器</td></tr>
<tr><td>系统范围</td><td>iOS客户端</td></tr>
<tr><td>用户目标</td><td>用户与指定服务器连接</td></tr>
<tr><td>前置条件</td><td>用户连网</td></tr>
<tr><td>执行过程</td><td>用户指定服务器信息<br>
发送连接请求<br>
Wait 通知<br>
If 超时 ： 返回链接错误信息<br>
Else ： <br>
服务器发送版本信息<br>
客户端检查版本信息<br>
如果不一致要求服务器传送跟更新<br>
客户端获得所有更新后，安装<br>
报告用户<br>
</td></tr>
<tr><td>后置条件</td><td>无</td></tr>
</tbody>
</table>


<table>
<tbody>
<tr><td>用况名称</td><td>用户登陆服务器</td></tr>
<tr><td>系统范围</td><td>iOS客户端</td></tr>
<tr><td>用户目标</td><td>用户登录服务器</td></tr>
<tr><td>前置条件</td><td>连接到服务器</td></tr>
<tr><td>执行过程</td><td>用户点击“我”按钮填写登录信息<br>
发送登录请求<br>
服务器检查登陆请求<br>（账号是否存在，密码是否正确，用户是否重复登录，是否有权限登录）<br>
If非法：发送错误通知返回注册登陆界面<br>
Else：发送登陆确认信息　个人信息页面<br>
</td></tr>
<tr><td>后置条件</td><td>无</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr><td>用况名称</td><td>用户修改资料</td></tr>
<tr><td>系统范围</td><td>iOS客户端</td></tr>
<tr><td>用户目标</td><td>修改资料</td></tr>
<tr><td>前置条件</td><td>用户已登录</td></tr>
<tr><td>执行过程</td><td>用户请求修改自己的资料<br>
服务器检查权限<br>
If有：进入修改界面<br>
玩家填写资料<br>
确认修改后资料上传至服务器，如果选择取消则服务器端不作任何改变<br>
Else：报错提示没有权限修改<br>
</td></tr>
<tr><td>后置条件</td><td>用户查看自己的资料</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr><td>用况名称</td><td>用户查看新闻</td></tr>
<tr><td>系统范围</td><td>iOS客户端</td></tr>
<tr><td>用户目标</td><td>查看首页新闻</td></tr>
<tr><td>前置条件</td><td>用户连接到服务器</td></tr>
<tr><td>执行过程</td><td>用户点击“首页”按钮<br>
跳转到缓存新闻<br>
用户指定服务器信息<br>
发送刷新请求<br>
Wait 新闻刷新<br>
If 超时 ： 返回链接错误信息<>br
Else ： <br>
服务器发送最新新闻<br>
报告用户<br>
</td></tr>
<tr><td>后置条件</td><td>无</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr><td>用况名称</td><td>用户刷新新闻</td></tr>
<tr><td>系统范围</td><td>iOS客户端</td></tr>
<tr><td>用户目标</td><td>刷新首页新闻</td></tr>
<tr><td>前置条件</td><td>用户连接到服务器</td></tr>
<tr><td>执行过程</td><td>用户下拉首页<br>
指定服务器信息<br>
发送刷新请求<br>
Wait 新闻刷新<br>
If 超时 ： 返回链接错误信息<br>
Else ： <br>
服务器发送最新新闻<br>
报告用户<br>
</td></tr>
<tr><td>后置条件</td><td>无</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr><td>用况名称</td><td>用户查看新闻详情／评论</td></tr>
<tr><td>系统范围</td><td>iOS客户端</td></tr>
<tr><td>用户目标</td><td>查看新闻详情和评论</td></tr>
<tr><td>前置条件</td><td>用户连接到服务器</td></tr>
<tr><td>执行过程</td><td>用户点击新闻条<br>
跳转到新闻详情／评论界面<br>
用户指定服务器信息<br>
发送请求<br>
Wait 显示新闻详情<br>
If 超时 ： 返回链接错误信息<br>
Else ： <br>
服务器发送最新新闻即相应评论<br>
报告用户<br>
用户左右滑动　分别显示即时评论和热门评论<br>
用户点击新闻标题　左右滑动　分别显示新闻详情及统计数据<br>
再次点击新闻标题　回到评论界面<br>
</td></tr>
<tr><td>后置条件</td><td>无</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr><td>用况名称</td><td>用户发送评论</td></tr>
<tr><td>系统范围</td><td>iOS客户端</td></tr>
<tr><td>用户目标</td><td>点评新闻</td></tr>
<tr><td>前置条件</td><td>用户连接到服务器</td></tr>
<tr><td>执行过程</td><td>用户向输入框输入评论　点击发送<br>
Wait 自己的评论被显示出来<br>
If 超时 ： 返回链接错误信息<br>
Else ： <br>
服务器处理并显示评论<br>
报告用户<br>
</td></tr>
<tr><td>后置条件</td><td>无</td></tr>
</tbody>
</table>

<table>
<tbody>
<tr><td>用况名称</td><td>用户查看历史通知</td></tr>
<tr><td>系统范围</td><td>iOS客户端</td></tr>
<tr><td>用户目标</td><td>查看评论回复等</td></tr>
<tr><td>前置条件</td><td>用户连接到服务器</td></tr>
<tr><td>执行过程</td><td>用户点击“通知”按钮　跳转到通知界面<br>
用户指定服务器信息<br>
发送刷新请求<br>
Wait 回复刷新<br>
If 超时 ： 返回链接错误信息<br>
Else ： <br>
服务器发送与用户相关的回复<br>
报告用户<br>
</td></tr>
<tr><td>后置条件</td><td>无</td></tr>
</tbody>
</table>