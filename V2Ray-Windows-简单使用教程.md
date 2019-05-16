V2Ray Windows 简单使用教程，由于 V2Ray 木有自带 GUI 配置界面，所以说客户端使用还是有一点点不那么方便的。

备注
以下教程均以使用了本站的一键安装 V2Ray 脚本为前提：最好用的 V2Ray 一键安装脚本 & 管理脚本
如果你还没有安装 V2Ray，可以参考这教程：V2Ray 一键搭建和优化详细图文教程

友情提示
为了简单方便起见，推荐使用 V2RayN：V2RayN 使用教程
为了简单方便起见，推荐使用 V2RayN：V2RayN 使用教程
为了简单方便起见，推荐使用 V2RayN：V2RayN 使用教程

下载 V2Ray
下载链接： https://github.com/v2ray/v2ray-core/releases/latest
然后选择 v2ray-windows-64.zip 下载，如果你的系统是 32 位的那就选择 v2ray-windows-32.zip。
下载完成，解压。
打开解压出来的文件夹 (例如 v2ray-xxxx-windows-64，xxxx为版本号)，然后将 config.json 重命名为 bak.json，或者你可以直接删除

获取 V2Ray 客户端配置文件
SSH 登录你的 VPS (如果你没登录)
输入 v2ray link 回车，你会得到 V2Ray 客户端配置文件 的链接，
打开链接之后，然后点击 Download
将解压出来的配置文件重命名为 config.json，并复制到之前解压出来的 V2Ray 文件夹目录

启动 V2Ray
打开之前解压出来的 V2Ray 文件夹目录，双击 v2ray.exe 启动即可
如下图片所示，V2Ray 已经启动了

启动 V2Ray
先最小化它，我们现在需要设置代理才能科学上网。


 
Firefox (火狐浏览器)
(什么？没有在使用 Firefox ，那赶紧来试用吧， Firefox Quantum，更好的浏览器。 )
打开选项，找到网络代理

火狐设置代理
选择手动代理设置，输入 127.0.0.1 和 2333，勾选 使用 Socks v5 代理 DNS，然后确定即可。

设置代理信息
OK，此时你已经自由了，赶紧打开 Google 找部十八减的大电影喵喵吧。哈哈

Chrome (谷歌浏览器)
安装 Proxy SwitchyOmega （如果你已经安装，知道怎么设置代理吧。。SOCKS5 协议，2333 端口 ）
在 Chrome 地址栏输入 chrome://extensions 打开扩展程序，之后
下载 Proxy SwitchyOmega ，打开链接后，找到 SwitchyOmega_Chromium.crx 下载，将下载完后的文件拖动到刚才打开的扩展程序的标签进行安装
然后点击 添加扩展程序 即可

添加扩展程序
在完成安装 Proxy SwitchyOmega 后，浏览器会自动打开一个 SwitchyOmega 选项的窗口，选择跳过教程，

跳过教程
选择 导入/导出，在线恢复，输入： https://github.com/FelisCatus/SwitchyOmega/wiki/GFWList.bak

在线恢复
选择 GFWed，设置代理端口为 2333，然后点击 应用选项

设置代理
然后右上角找到 Proxy SwitchyOmega 图标，点击它，再点击自动切换

切换代理
OK，此时你已经自由了，赶紧打开 Google 找部十八减的大电影喵喵吧。哈哈


 
备注
那个设置代理端口的啊，至于为什么是 2333，那是因为我的写的一键安装 V2Ray 脚本生成的客户端配置文件使用的端口是 2333 啊。。。

结束
好吧，其实你也许想要问了，那个 V2Ray 的运行窗口能关闭吗？
关闭了，V2Ray 就退出了咯。。
哈哈哈哈，这个教程其实也是无聊让你折腾折腾而已。。
来看一下其他的吧，可以自动切换 V2Ray 服务器，当然也不会有那个 V2Ray 运行窗口
看这里：V2RayN 使用教程