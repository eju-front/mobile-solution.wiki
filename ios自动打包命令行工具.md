##自动打包命令行工具
支持`xcodeproj`和`xcworkspace`
###使用前
请确保您的工程中`bundle identifier`，`Team`，`Code Signing`等配置正确。
###使用方法
~~~sh
$ cd ipa-build-dir
# 打包xcodeproj
$ bash ipa-build your_proj_path
# 打包xcworkspace
$ bash ipa-build your_proj_path -w -s your_proj_scheme
~~~
如打包成功，前往您的工程目录，会看到`build`文件夹，该目录结构为： <br/>

~~~
/build
	/ipa-build
	/Release-iphoneos
~~~
您的ipa包在`ipa-build`目录下。
###其他
默认打包为`Release`版本，如需`Debug`版本可自行修改`ipa-build`源文件，将`build_config`参数值修改为`Debug`。
`ipa-build`提供上传至蒲公英功能，如需要此项功能，请打开源文件，自行配置[蒲公英平台](!https://www.pgyer.com/doc/api#paramInfo)相关参数。![custom](custom.png)