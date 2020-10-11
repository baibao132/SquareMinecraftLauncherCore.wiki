* # A line of  code starts quickly.
![](http://106.15.229.246/libraries/SG.png)

There are six overloads.

Talk about what each parameter means.

String version MC version.

String java java path .

Int RAM java virtual memory size, typically 512,，1024.

String name      game name, support Chinese.

String uuid  UUid forgenuine and externallogins.

String token     tokenfor genuine and external logins.

String yggdrasilURLORID  Unified Pass ID or external login URL.

String JVMparameter  JVM parameters.

String Rear Parameter  rear parameters.

AuthenticationServerMode authentication method, yggdrasil and Unified Pass, respectively.

String username     genuine login account.

String password     genuine login password.

You can start quickly with the parameter instructions above!
Cases:

```
SquareMinecraftLauncher.Minecraft.Game game = new SquareMinecraftLauncher.Minecraft.Game(); // Declared Object
await game.StartGame(DIYvar.Main1.GameVersion.Text, DIYvar.Main1.javaw.Text, Convert.ToInt32(DIYvar.Main1.RAM.Text), TB1.Text, DIYvar.Main1.JVM.Text, arg);
```

Game events:

```
Game. LogEvent s.new  Game.LogDel(log); //log event.
Game. ErrorEvent . . . new  Game.ErrorDel(error);(error);// Error event.
```

The error events error parameter has a property, SeriousError,thatis, the error that caused the game to crash.

* # Common classes

Most of the work on Minecraft is in the Tools class.

Let's take a look at some of the methods in the Tools class! 

![](http://118.31.6.246/libraries/tools.png)

Only part of the explanation is provided for the relevant method.

Statement:

'SquareMinecraftLauncher.Minecraft.Tools = new SquareMinecraftLauncher.Minecraft.Tools();'

## Take the download address class MinecraftDownload

![](http://106.15.229.246/libraries/MD.png)

DownloadLiteloader and DownloadOptifine are generally not available, and these extensions are automatically downloaded full-time.
Subsequent automatic installations will be explained one by one.

Statement:

'SquareMinecraftLauncher.MinecraftDownload  MinecraftDownload = new SquareMinecraftLauncher.MinecraftDownload();

* # Download the class Gac.
Download the relevant files exclusively.
How to use it:

```
Gac.DownLoadFile downLoadFile = new Gac.DownLoadFile();
downLoadFile.AddDown(); // Add download.
downLoadFile.doSendMsg += DownLoadFile_doSendMsg;// Increase download events.
```

This method is recommended:

```
//ly source,path save path,url download address.
       public static int id = 0;
       internal int Download(string path, string ly, string url)
        {
           this.dlf.AddDown(url, path.Replace(System.IO.Path.GetFileName(path), ""), System.IO.Path.GetFileName(path), id); // Add downloads.
           this.dlf.StartDown(3); Start downloads
            id++;
            return id - 1;
     }
```

* # The Tools class - complement the full article.

If you want to start Minecraft,you'll need to complete the corresponding file.

And the last thing that can be missing is when the libraries(dependency libraries), dependent libraries are jar-type files. jar

Assets(resource file) this supplement, can be made up or not, mainly to see that the user does not need it.

Let's talk about librariesfirst! 

## The "libraries"(depending on the library).

The dependency library contains Natives.

Natives needs to be unzips, but don't worry about this, we automatically unzips Natives when the game starts.

Let's look at what you need to do to complete the libraries. libraries

![](http://106.15.229.246/libraries/bqlib.png)

public MCDownload[] GetMissingFile(string version);is generally called Method.

So take it as an example.

String version MC version.

This method provides a missing dependency library(including Natives).

Its return value is the MCDownload array.

The MCDownload array is a custom type.

Let's see what types of it are.

```
namespace SquareMinecraftLauncher.Minecraft
{
    public sealed class MCDownload
    {
        public MCDownload();

        //
        //Summary: 
        //       Download the URL.
        public string Url { get; }
        //
        //Summary: 
        //       The download path.
        public string path { get; }
    }
}
```
Just download it through this array.

You can download by using the Gac class.

## Assets(resource file).
Resource files, the amount of files to download is relatively large, for Chinese users, launcher developers can filter out unnecessary language files, reduce the need to download the amount of files of resource files.

Because of the large number of resource file files, it is recommended to set the thread to 3, one for each download and one way to download.

Let's talk about how to get the missing Assets. 

You can use the MCDownload[] GetMissingAsset(string version) class.

Version MC version.

Download the same way, but if you do not use the above I said way to download, the memory footprint willbe very high, cpu is very high, want to reduce it then you need to use algorithms for sub-download.

* # The Tools class - method explains .

## Depends on the library method.

public MCDownload[] GetAllFile(string version);

Explanation: Take all dependent libraries (including Naives),the parameter version version.

public MCDownload[] GetAllLibrary(string version);

Explanation: Take all dependent libraries (without Naives),the parameter version version.

public MCDownload[] GetAllNatives(string version);

Explanation: Take all Naives,parameter version version.

public MCDownload[] GetAllTheAsset(string version);

Explanation: Take all asset,parameter version version.

public MCDownload[] GetTheExistingLibrary(string version);

Explanation: Take the dependent library that exists (does not contain Naives),the parameter version version.

public MCDownload,  GetMissingAsset(string version);

Explanation: Take the missing Asset,the parameter version version.

public MCDownload[] GetMissingFile(string version);

Explanation: Take the missing dependency library (including Naives),the parameter version version.

public MCDownload[] GetMissingLibrary(string version);

Explanation: Take the missing dependency library (which does not contain Naives),the parameter version version.

public MCDownload[] GetMissingNatives(string version);

Explanation: Take the missing Naives,the parameter version version.

## The Forge method.
public bool ForgeExist(string version, ref string ForgeVersion);

Explanation: Is there Forge,the parameter version, and the Forge version is returned.

public bool ForgeExist(string version); 

Explanation: Is there Forge,the parameter version.

public Task ForgeInstallation(string ForgePath, string version, string java); 

Explanation: Install Forge asynchronously,parameter Forge downloaded good path, version,java path (javaw.exe).

public Task GetCompareForgeVersions(string version); 

Explanation: Asynchronous Forge comparison, parameter version Note: Used to determine whether it is up-to-date.

public string GetLocalForgeVersion(string version); 

Explanation: Take the version installed by forge version,  parameter version.

public Task GetMaxForge(string version); 

Explanation: Asynchronously take the largest Forge version, the  parameter version.

## The Liteloder method.


public bool LiteloaderExist(string version);

Explanation: Is there a Liteloader,the parameter version.

public bool LiteloaderExist(string version, ref string LiteloaderVersion);

Explanation: Is there a Liteloader,parameter version, returning the Liteloader version.

public Task liteloaderInstall(string version);

Explanation: Install Liteloader asynchronously,parameter version.

## The OptiFine method.

public bool OptifineExist(string version);

Explanation: Is there an Optifine,the parameter version.

public bool OptifineExist(string version, ref string OptifineVersion);

Explanation: Is there an Optifine,parameter version, returning the Optifine version.

public Task OptifineInstall(string version, string patch);

Explanation: Asynchronous Optifine installation, parameter version ，patch Note:Patchparameters are available through the OptifineList array.

## Fabric-related methods.

public bool FabricExist(string version);

Explanation: WhetherFabric exists,parameter MC version.

## Sign in to the relevant method.
public UnifiedPass GetUnifiedPass(string ID, string username, string password);

Explanation: Take unified pass token,，uuid,，name,parameter   server ID,accountnumber, password.

public UnifiedPassesTheSkin[] GetUnifiedPassesTheSkin(string ID, string username, string password);

Explanation: Take unified pass skin, parameter server  Server ID,account number, password.

public Getlogin MinecraftLogin(string username, string password);

Explanation: Take My World Genuine Login token,，uuid,name,parameter  account number, password. ，

public Skin GetAuthlib_Injector(string yggdrasilURL, string username, string password);

Explanation:yggdrasil login, parameters:   yggdrasil address, account number, password provided by Skin Station.

## Other methods.

public void SetMinecraftFilesPath(string Path)

Explanation: Modify .Minecraft Path ,Parameter New .Minecraft path (There is no need to specify the .minecraft folder, only the .minecraft folder)

public bool ChangeTheTitle(string Text);

Explanation: Modify the game title, parameter: Modify the title Note: You need to wait for the game to start successfully before calling the method, otherwise it will not work.

public void DownloadSourceInitialization(DownloadSource downloadSource);

Explanation: Download Initialization, Parameter: Download Mode Note: There are two ways to download: bmclapi and official download.

public AllTheExistingVersion[] GetAllTheExistingVersion();

Explanation: Take the locally existing version.

public string GetJavaPath();

Explanation: Take the Java path (javaw.exe).

public MemoryInformation GetMemorySize();

Explanation: Take the appropriate memory.

public int GetOSBit();

Explanation: Take the number of system digits.

public void UninstallTheExpansionPack(ExpansionPack ExpansionPack, string version);

Explanation: Uninstall extension package(Forge, etc.),  parameters to uninstall the extension package, version.

## The method of taking the list.

public Task<MCVersionList[]> GetMCVersionList();

Explanation: Asynchronously take the list of downloaded MC versions.

public Task<OptiFineList[]> GetOptiFineList(string version);

Explanation: Asynchronous download OptiFine list, parameter:  version .

public Task<LiteloaderList[]> GetLiteloaderList();

Explanation: Asynchronously take the download Liteloader list.

public Task<ForgeList[]> GetForgeList(string version);

Explanation: Asynchronous take download Forge list, parameter: version.
* # Automatic installation.

Forge is installed automatically.

Forge automatic installation can be found in the tools class.

Let's first look at the parameters for forge's auto-installation method.

public Task ForgeInstallation(string ForgePath, string version, string java);

ForgePath is the Forge download path, by default: take the default download path for the download address.

Version is the MC version that needs to be installed, and if the installation version does not match the Forge specified version, a startup error will occur or an exception will be thrown.

Java is the java path, and this parameter is provided for installation for version 1.13 and above.

* # Liteloader is installed automatically.

The function can be found in the tools class.

public async Task liteloaderInstall(string version)

Version MC version.

Optifine is installed automatically.

public async Task OptifineInstall(string version, string patch)

Version MC version.

Patch is the patch content in the element item that needs to be installed in the array returned by the MC version Optifine patch text 

* # Fabric installs and gets .

## Fabric gets.

public async Task<string[]> FabricmcList(string version)

Explanation: Asynchronously gets fabric Fabric list, parameter MC version.

## Automatic Fabric installation

public async Task FabricmcVersionInstall(string version,string loaderVersion)

Explanation: Asynchronous Fabric is installed automatically, parameter version gets the element content in the Fabric list array.

* # The Assets file download algorithm will be explain
