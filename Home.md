
ReviewBoard是一款开源的代码review工具，包括服务器端程序（reveiwboard）和客户端命令行（RBTools）。用户可以通过RBTools的一些列命令在客户端提交request,但是使用和安装都有很多不便。Tao-ReviewBoard是淘宝开发的基于eclipse的reviewboard插件，能很好的解决安装和使用的问题。这个插件已经在淘宝使用近一年，现把工具开源，希望有更多的人加入到开源工具的发展中来。
### Tao-ReviewBoard工具的由来:
为了使用ReviewBoard，用户不得不安装一系列软件，且安装过程非常繁琐和复杂；在使用ReviewBoard提交和更新Request时，用户必须使用复杂的命令来执行相关的操作。另外，在通过命令行提交的过程中，对中文的处理和不同编码的文件支持很不好，Tao-ReviewBoard从java用户出发，开发了基于eclipse的reviewboard代码评审插件。
### Tao-ReviewBoard工具介绍
Tao-ReviewBoard是在eclipse上开发的一款ReviewBoard代码评审插件，它很好的解决了安装和操作等问题，使reviewboard的使用更加方便。该插件目前支持ReviewBoard1.6及以上版本。现在，你已经不再需要在本地安装任何其它额外软件（甚至无需安装Subversion），也不再需要记住任何脚本和命令；在Eclipse中安装ReviewBoard插件后，提交和更新Request的操作将非常便捷，你只需要选中需要提交的代码或目录，然后右键Team进行相关操作即可完成Request的提交和更新（且支持Pre-Commit和Post-Commit方式）。
### Tao-ReviewBoard的发展（主要版本）
V1.0.0 发布时间 2011年10月。主要功能：pre和post方式提交rb的request。只支持svn代码库。 相关文档和安装说明见代码库。期待更多的人能加入到插件的发展中来。
### 插件如何安装：
下载后，将plugins下两个jar包拷贝至eclipse下的dropins目录（推荐）或者是plugins目录下即可。
### 插件联系人：
王小华-花名千丫 qianya@taobao.com\88370606@qq.com ,黄涛-花名智清 zhiqing.ht@alibaba-inc.com