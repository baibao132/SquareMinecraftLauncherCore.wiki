* ##  使用前须知
由于.NET中默认连接数的限制，您需要手动覆盖默认连接数以确保中的某些函数能够正常执行。
您可以在App.xaml.cs或程序的入口点添加以下代码完成修改(最大值不能超过1024)
```
ServicePointManager.DefaultConnectionLimit = 512;
```

* ##  一行代码快速启动

共有六个重载

谈谈每个参数代表什么意思

string version    MC版本

string java      java路径(精确到javaw.exe或java.exe[带日志])

int RAM          java虚拟内存大小，一般为512，1024(MB)

string name      游戏名，支持中文

string uuid      UUid，用于正版登录和外置登录

string token     token，用于正版登录和外置登录

string yggdrasilURLORID     统一通行证ID或外置登录网址

string JVMparameter         JVM参数

string RearParameter        后置参数

AuthenticationServerMode authentication         验证方式，分别为yggdrasil和统一通行证（英文）

string username     正版登录账号

string password     正版登录密码

通过上面的参数说明就可以进行快速启动啦！
例：

```
SquareMinecraftLauncher.Minecraft.Game game = new SquareMinecraftLauncher.Minecraft.Game();//声明对象
await game.StartGame("1.7.10", GetJavaInstallationPath() + @"\bin\javaw.exe", 4096, "Ayndpa");
```

游戏事件：

```
game.LogEvent += new Game.LogDel(log);//log事件
game.ErrorEvent += new Game.ErrorDel(error);//错误事件
```

错误事件error参数中有个属性SeriousError，用于获取严重的错误，也就是导致游戏崩溃的错误

---
* ## 常用类
大部分关于Minecraft的操作都在Tools类中
我们来看看Tools类中有哪些函数吧！

对于相关函数只解释部分

声明：

`SquareMinecraftLauncher.Minecraft.Tools tools = new SquareMinecraftLauncher.Minecraft.Tools();`

### 取下载地址类 MinecraftDownload

DownloadLiteloader和DownloadOptifine一般是用不到的，补全时会自动下载这些扩展
后续的自动安装如何安装后续会一一说明
声明：

`SquareMinecraftLauncher.MinecraftDownload minecraftDownload = new SquareMinecraftLauncher.MinecraftDownload();`

### 下载类 Gac
专门下载相关文件
使用方法：

```
Gac.DownLoadFile downLoadFile = new Gac.DownLoadFile();
downLoadFile.AddDown();//增加下载
downLoadFile.doSendMsg += DownLoadFile_doSendMsg;//增加下载事件
```

推荐使用这种方法：

```
//ly来源，path保存路径，url下载地址
       public static int id = 0;
       internal int Download(string path, string ly, string url)
        {
           this.dlf.AddDown(url, path.Replace(System.IO.Path.GetFileName(path), ""), System.IO.Path.GetFileName(path), id);//增加下载
            this.dlf.StartDown(3);//开始下载
            id++;
            return id - 1;
     }
```

---
* # Tools类-补全篇
想启动Minecraft，则需要补全对应的文件

而最不能缺少的时libraries（依赖库），依赖库都是jar类型文件

Assets（资源文件）这一项补全，可以补全或不补全，主要还是看用户需不需要它

先谈谈libraries（依赖库）吧！

## libraries（依赖库）
依赖库中包含Natives

Natives是需要解压的，但无需担心这个，游戏启动时我们会自动解压Natives

我们来看看补全libraries需要用到哪些函数

一般来说都会调用public MCDownload[] GetMissingFile(string version);函数

所以就以它为例吧

string version   MC版本

该函数会提供出缺少的依赖库（包括Natives）

它的返回值为MCDownload数组

MCDownload数组是一个自定义类型

我们看看它当中有哪些类型

```
namespace SquareMinecraftLauncher.Minecraft
{
    public sealed class MCDownload
    {
        public MCDownload();

        //
        // 摘要:
        //     下载网址
        public string Url { get; }
        //
        // 摘要:
        //     下载路径
        public string path { get; }
    }
}
```
只要通过这个数组就可以下载了

可以通过使用Gac类进行下载

## Assets（资源文件）
资源文件，需要下载的文件量比较大，对于中国用户，启动器开发者可以去筛选掉不必要的语言文件，减轻需下载资源文件的文件量

因为资源文件文件量大的原因，建议将线程设置为3个，每下载完成一个再下一个的方式去下载

来讲讲怎么获取缺少的Assets吧

可以通过Tools类中的MCDownload[] GetMissingAsset(string version)函数

version MC版本

下载方式一样，只不过如果不采用以上我说的方式去下载的话，内存占用率将会很高，cpu很高，想降低它那么就需运用算法进行分次下载

* # Tools类-函数解释

### 依赖库函数
public MCDownload[] GetAllFile(string version);

解释：取所有依赖库（包含Naives），参数 version 版本

public MCDownload[] GetAllLibrary(string version);

解释：取所有依赖库（不包含Naives），参数 version 版本

public MCDownload[] GetAllNatives(string version);

解释：取所有Naives，参数 version 版本

public MCDownload[] GetAllTheAsset(string version);

解释：取所有Asset，参数 version 版本

public MCDownload[] GetTheExistingLibrary(string version);

解释：取存在的依赖库（不包含Naives），参数 version 版本

public MCDownload[] GetMissingAsset(string version);

解释：取缺少的Asset，参数 version 版本

public MCDownload[] GetMissingFile(string version);

解释：取缺少的依赖库（包含Naives），参数 version 版本

public MCDownload[] GetMissingLibrary(string version);

解释：取缺少的依赖库（不包含Naives），参数 version 版本

public MCDownload[] GetMissingNatives(string version);

解释：取缺少的Naives，参数 version 版本

### Forge函数
public bool ForgeExist(string version, ref string ForgeVersion);
解释：是否存在Forge，参数 版本，返回Forge版本

public bool ForgeExist(string version);
解释：是否存在Forge，参数 版本

public Task<bool> ForgeInstallation(string ForgePath, string version, string java);
解释：异步 安装Forge，参数 Forge下载好的路径，版本，java路径（javaw.exe）

public Task<bool> GetCompareForgeVersions(string version);
解释：异步 Forge比较，参数 版本 注：用于确定是否最新

public string GetLocalForgeVersion(string version);
解释：取版本安装的Forge版本， 参数 版本

public Task<ForgeList> GetMaxForge(string version);
解释：异步 取最大的Forge版本， 参数 版本

### Liteloder函数


public bool LiteloaderExist(string version);

解释：是否存在Liteloader，参数 版本

public bool LiteloaderExist(string version, ref string LiteloaderVersion);

解释：是否存在Liteloader，参数 版本，返回Liteloader版本

public Task<bool> liteloaderInstall(string version);

解释：异步 安装Liteloader，参数 版本

### OptiFine函数
public bool OptifineExist(string version);

解释：是否存在Optifine，参数 版本

public bool OptifineExist(string version, ref string OptifineVersion);

解释：是否存在Optifine，参数 版本，返回Optifine版本

public Task<bool> OptifineInstall(string version, string patch);

解释：异步 Optifine安装，参数 版本，patch 注：patch参数可以通过OptifineList数组中获得

### Fabric相关函数

public bool FabricExist(string version);

解释：Fabric是否存在 ， 参数 MC版本

### 登录相关函数
public UnifiedPass GetUnifiedPass(string ID, string username, string password);

解释：取统一通行证token，uuid，name， 参数 服务器ID，账号，密码

public UnifiedPassesTheSkin[] GetUnifiedPassesTheSkin(string ID, string username, string password);

解释：取统一通行证皮肤， 参数 服务器ID，账号，密码

public Getlogin MinecraftLogin(string username, string password);

解释：取我的世界正版登录token，uuid，name， 参数 账号，密码

public Skin GetAuthlib_Injector(string yggdrasilURL, string username, string password);

解释：yggdrasil登录， 参数：皮肤站提供的yggdrasil地址，账号，密码

public string GetMinecraftSkin(string uuid);

解释：取我的世界正版皮肤， 参数 uuid

## 微软登录

微软登录分为三个类，MinecraftLogin，MicrosoftLogin，Xbox

在第一次登录时一定要执行microsoftLogin.Login()进行微软登录，然后调用microsoftLogin.GetToken()获取微软Token，其中access_token可直接登录，而refresh_token是在以后需要进行微软登录时获取有效的MinecraftToken的微软Token。所以refresh_token需妥善保存，以后登录时需要用到。

```
//第一次启动时可以直接这样调用，可以直接获取Minecraft的Token
bool auto = false;//true是登录电脑设置里的微软账户，false是登录其他账户
MicrosoftLogin microsoftLogin = new MicrosoftLogin(auto);
Xbox XboxLogin = new Xbox();
string Minecraft_Token = new MinecraftLogin().GetToken(XboxLogin.XSTSLogin(XboxLogin.GetToken(microsoftLogin.GetToken(microsoftLogin.Login()).access_token)));
```

```
//之后的获取MinecraftToken函数
MicrosoftLogin microsoftLogin = new MicrosoftLogin();
Xbox XboxLogin = new Xbox();
string refresh_token = "之前保存的refresh_token";
string Minecraft_Token = new MinecraftLogin().GetToken(XboxLogin.XSTSLogin(XboxLogin.GetToken(microsoftLogin.RefreshingTokens(refresh_token)));
```
uuid和name的获取
```
MinecraftLogin minecraftlogin = new MinecraftLogin();
var Minecraft = minecraftLogin.GetMincraftuuid("获取的Minecraft_Token");
string uuid = Minecraft.uuid;
string name = Minecraft.name;
```

以上就是微软登录的正确方式

### 其他函数

public void SetMinecraftFilesPath(string Path) 

解释：修改.Minecraft路径  参数:新.minecraft路径(无需指定到.minecraft文件夹里，只能指定到.minecraft文件夹外)

public bool ChangeTheTitle(string Text);

解释：修改游戏标题， 参数：修改标题内容 注：需等待游戏启动成功后再调用该函数，否则将无效

public void DownloadSourceInitialization(DownloadSource downloadSource);

解释：下载初始化， 参数：下载方式 注：下载方式有两种：bmclapi和官方下载

public AllTheExistingVersion[] GetAllTheExistingVersion();

解释：取本地存在的版本

public List<JavaVersion> GetJavaPath();

解释：取Java路径（javaw.exe）

public MemoryInformation GetMemorySize();

解释：取合适内存

public int GetOSBit();

解释：取系统位数

public ServerInfo GetServerInformation(string ip, int port);

解释：取服务器状态， 参数 ip地址，端口号

public void UninstallTheExpansionPack(ExpansionPack ExpansionPack, string version);

解释：卸载扩展包（Forge等）， 参数 需卸载的扩展包，版本

### 取列表函数
public Task<MCVersionList[]> GetMCVersionList();

解释：异步 取下载MC版本列表

public Task<OptiFineList[]> GetOptiFineList(string version);

解释：异步 取下载OptiFine列表， 参数：版本

public Task<LiteloaderList[]> GetLiteloaderList();

解释：异步 取下载Liteloader列表

public Task<ForgeList[]> GetForgeList(string version);

解释：异步 取下载Forge列表， 参数：版本
* # 自动安装
## Forge自动安装

Forge自动安装可以在tools类找到

我们先看看Forge自动安装函数要哪些参数

public Task<bool> ForgeInstallation(string ForgePath, string version, string java);

ForgePath是Forge下载路径，默认：取下载地址的默认下载路径

version是需安装的MC版本，如果安装版本与Forge指定版本不符，则将会出现启动错误，或被抛出异常

java是java路径，提供这个参数是为了1.13及以上版本提供安装

## Liteloader自动安装

该函数可以在tools类中找到

public async Task<bool> liteloaderInstall(string version)

version MC版本

## Optifine自动安装

public async Task<bool> OptifineInstall(string version, string patch)
version MC版本

patch 是获取该MC版本Optifine返回的数组中的需要安装的元素项里的patch内容

* # Fabric安装和获取

## Fabric获取

public async Task<string[]> FabricmcList(string version)

解释: 异步 获取Fabric列表 ，参数 MC版本

public async Task<bool> FabricmcVersionInstall(string version,string loaderVersion)

解释：异步 Fabric自动安装 ,参数 版本 获取的Fabric列表数组里的元素内容

## Assets文件下载算法

```
public class GacDownload
    {
        Thread[] Threads = new Thread[0];
        SquareMinecraftLauncher.Minecraft.MCDownload[] download = new SquareMinecraftLauncher.Minecraft.MCDownload[0];
        int EndDownload = 0;
        public GacDownload(int thread, SquareMinecraftLauncher.Minecraft.MCDownload[] download) 
        {
            Threads = new Thread[thread];
            this.download = download;
        }

        public GacDownload(SquareMinecraftLauncher.Minecraft.MCDownload[] download) 
        {
            Threads = new Thread[3];
            this.download = download;
        }

        int ADindex = 0;
        private SquareMinecraftLauncher.Minecraft.MCDownload AssignedDownload()
        {
                if (ADindex == download.Length) return null;
                ADindex++;
                return download[ADindex - 1];
        }

        public void StartDownload() 
        {
            for (int i = 0;i < Threads.Length;i++) 
            {
                Threads[i] = new Thread(DownloadProgress);
                Threads[i].IsBackground = true;
                Threads[i].Start();//启动线程
            }
        }

        private async void DownloadProgress() 
        {
            List<FileDownloader> files = new List<FileDownloader>();
            for (int i = 0; i < 3; i++)
                {
                    SquareMinecraftLauncher.Minecraft.MCDownload download = AssignedDownload();//分配下载任务
                try
                {
                    if (download != null)
                    {
                        FileDownloader fileDownloader = new FileDownloader(download.Url, download.path.Replace(System.IO.Path.GetFileName(download.path), ""), System.IO.Path.GetFileName(download.path));//增加下载
                        fileDownloader.download(null);
                        files.Add(fileDownloader);
                    }
                }
                catch (Exception ex)//当出现下载失败时，忽略该文件
                {
                    Console.WriteLine(ex.Message);    
                }
            }
            if (files.Count == 0) return;
            await Task.Factory.StartNew(() =>
            {
                while (true)//循环检测当前线程files.Count个下载任务是否下载完毕
                {
                    int end = 0;
                    for (int i = 0; i < files.Count; i++)
                    {
                        if (files[i].download(null) == files[i].getFileSize())
                        {
                            end++;
                        }
                    }
                    Console.WriteLine(EndDownload);

                    if (end == files.Count)//完成则递归当前函数
                    {
                        EndDownload += files.Count;
                        DownloadProgress();//递归
                        return;
                    }
                    Thread.Sleep(1000);
                }
            });
        }

        public bool GetEndDownload() 
        {
            return EndDownload == download.Length ? true : false;
        }
    }
```
* # CurseForge函数

CurseForge涉及到CurseForge，ModCurseForge，ModpackCurseForge，ResourcePackCurseForge，WorldCurseForge 这几个类和CurseForgeInterface接口

## CurseForgeInterface接口

接口中有以下函数

搜索：                             name：搜索名

Task<List<CurseForgeItem>> Search(string name);

热门：

Task<List<CurseForgeItem>> popular();

取下载地址            LatestFilesItem：CurseForgeItem里的LatestFilesItem[]元素

MCDownload download(GameVersionLatestFilesItem LatestFilesItem);

安装               download：下载地址

Task<bool> Install(MCDownload download);

## CurseForgeItem类

```
        public class AttachmentsItem
        {
            /// <summary>
            /// 图片或详情图
            /// </summary>
            public string thumbnailUrl { get; set; }
        }


        public class CategoriesItem
        {
            /// <summary>
            /// 类别名
            /// </summary>
            public string name { get; set; }
            /// <summary>
            /// 类别图片
            /// </summary>
            public string url { get; set; }
        }

        public class GameVersionLatestFilesItem
        {
            /// <summary>
            /// 游戏版本
            /// </summary>
            public string gameVersion { get; set; }
            /// <summary>
            /// 
            /// </summary>
            internal int projectFileId { get; set; }
            /// <summary>
            /// 文件名
            /// </summary>
            public string projectFileName { get; set; }
        }

        public class CurseForgeItem
    {
            internal int id { get; set; }
            /// <summary>
            /// 名称
            /// </summary>
            public string name { get; set; }
            /// <summary>
            /// 图标及详情图片
            /// </summary>
            public List<AttachmentsItem> attachments { get; set; }
        /// <summary>
        /// curseforge页面
        /// </summary>
        public string websiteUrl { get; set; }
        /// <summary>
        /// 说明
        /// </summary>
            public string summary { get; set; }
            /// <summary>
            /// 类别
            /// </summary>
            public List<CategoriesItem> categories { get; set; }
            /// <summary>
            /// 文件详情
            /// </summary>
            public List<GameVersionLatestFilesItem> gameVersionLatestFiles { get; set; }
        }
```

## CurseForge继承类

以下是ModCurseForge，ModpackCurseForge，ResourcePackCurseForge，WorldCurseForge解释

ModCurseForge，ModpackCurseForge，ResourcePackCurseForge，WorldCurseForge继承于CurseForgeInterface接口
```
CurseForgeInterface CurseForge = new ModCurseForge();//声明对象
CurseForgeInterface CurseForge = new ModpackCurseForge();//声明对象
CurseForgeInterface CurseForge = new ResourcePackCurseForge();//声明对象
CurseForgeInterface CurseForge = new WorldCurseForge();//声明对象
```
后续操作与CurseForgeInterface接口说明相同

例：
```
CurseForgeInterface CurseForge = new ModCurseForge();
var item = await CurseForge.popular();
foreach(var i in item)
{
      Console.WriteLine(i.name + "   " + i.summary);//name名称 summary说明
}
CurseForge.download(item[0].gameVersionLatestFiles[0]);//下载
```
## CurseForge类

可以通过该类获取CurseForge类别和CurseForge支持的版本

取CurseForge支持的游戏版本

public async Task<string[]> GetVersion()

取CurseForge类别

public async Task<List<category>> Getcategory()

该类可用于筛选类别和版本

例：

```
CurseForge curse = new CurseForge();
var obj = await curse.Getcategory();//取类别
string[] version = await curse.GetVersion();//取CurseForge支持的版本
```

