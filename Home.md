# SquareMinecraftLauncherCore开发文档
* ##  一行代码快速启动
![](http://118.31.6.246/libraries/SG.png)

共有六个重载

谈谈每个参数代表什么意思

string version    MC版本

string java      java路径

int RAM          java虚拟内存大小，一般为512，1024

string name      游戏名，支持中文

string uuid      UUid，用于正版登录和外置登录

string token     token，用于正版登录和外置登录

string yggdrasilURLORID     统一通行证ID或外置登录网址

string JVMparameter         JVM参数

string RearParameter        后置参数

AuthenticationServerMode authentication         验证方式，分别为yggdrasil和统一通行证（英文）

username     正版登录账号

password     正版登录密码

通过上面的参数说明就可以进行快速启动啦！
例：

`SquareMinecraftLauncher.Minecraft.Game game = new SquareMinecraftLauncher.Minecraft.Game();//声明对象`

`await game.StartGame(DIYvar.Main1.GameVersion.Text, DIYvar.Main1.javaw.Text, Convert.ToInt32(DIYvar.Main1.RAM.Text), TB1.Text, DIYvar.Main1.JVM.Text, arg);`

游戏事件：

`game.LogEvent += new Game.LogDel(log);`

`game.ErrorEvent += new Game.ErrorDel(error);`

error事件中有个属性SeriousError，用于获取严重的错误，也就是导致游戏崩溃的错误

* ## 常用类
大部分关于Minecraft的操作都在Tools类中
我们来看看Tools类中有哪些方法吧！
![](http://118.31.6.246/libraries/tools.png)

对于相关方法我就不一一解释了，我在库里写了相关注释应该可以看到

声明：

`SquareMinecraftLauncher.Minecraft.Tools tools = new SquareMinecraftLauncher.Minecraft.Tools();`

### 取下载地址类 MinecraftDownload
![](http://118.31.6.246/libraries/MD.png)

DownloadLiteloader和DownloadOptifine一般是用不到的，补全时会自动下载这些扩展
后续的自动安装如何安装后续会一一说明
声明：

`SquareMinecraftLauncher.MinecraftDownload minecraftDownload = new SquareMinecraftLauncher.MinecraftDownload();`

### 下载类 Gac
专门下载相关文件
使用方法：

`Gac.DownLoadFile downLoadFile = new Gac.DownLoadFile();`

`downLoadFile.AddDown();//增加下载`

`downLoadFile.doSendMsg += DownLoadFile_doSendMsg;//增加下载事件`

推荐使用这种方法：

`        public static int id = 0;
//ly来源，path保存路径，url下载地址
        internal int Download(string path, string ly, string url)
        {
            this.dlf.AddDown(url, path.Replace(System.IO.Path.GetFileName(path), ""), System.IO.Path.GetFileName(path), id);//增加下载
            this.dlf.StartDown(3);//开始下载
            id++;
            return id - 1;
     }`



# 后续还未完成。