## 1、GitHub 仓库加入 CocoaPods 管理
一：.podspec 文件配置：<br>
1）打开终端：cd 所要添加工程路径<br>
2）pod spec create 文件名称（podspec）<br>
3）配置 podspec（下面英文都很简单就不一一翻译了），下面是我配置自已一个仓库的信息，也可参考其他知名第三方信息配置
```
Pod::Spec.new do |s|
    s.name         = 'SGQRCode'
    s.version      = '3.0.1'
    s.summary      = 'An easy way to use BarCode and QRCode scan library for iOS'
    s.homepage     = 'https://github.com/kingsic/SGQRCode'
    s.license      = 'Apache-2.0'
    s.authors      = {'kingsic' => 'kingsic@126.com'}
    s.platform     = :ios, '8.0'
    s.source       = {:git => 'https://github.com/kingsic/SGQRCode.git', :tag => s.version}
    s.source_files = 'SGQRCode/**/*.{h,m}'
    s.resource     = 'SGQRCode/SGQRCode.bundle'
    s.requires_arc = true
end
```

4）通过 pod lib lint 来检测一下信息配置是否通过（成功），若不通过会有 error 提示，根据对应提示做修改即可，这里不作说明；<br>
成功会出现的提示信息：<br>
```
-> SGQRCode（3.0.1）<br>
SGQRCode passed validation
```

5）pod trunk push 推送到 CocoaPods；
成功会出现的提示信息：（一般第四步没有问题，这一步不会出现问题，看个人网速可能要等上一会会）
```
[!] Found podspec 'SGQRCode.podspec'
updating spec repo 'master'
Validating podspec
 -> SGQRCode (3.0.1)

Updating spec repo 'master'

  Congrats
  Nov 27th, 08:09
  SGQRCode (3.0.1) successfully published
  https://cocoapods.org/pods/SGQRCode
  Tell your friends?
```

6）push 成功之后可通过：[CocoaPods Specs](https://github.com/CocoaPods/Specs/tree/master/Specs) 查看自己刚刚上传的 podspec ，也可能查不到的昂，博主之前就遇到过一次

二：注意点说明：<br>
1）配置信息填好之后上传到 GitHub 仓库，配置 releases 对应你上传版本号，版本号应为：3.0.1 切不可加v：v3.0.1；博主第一次就碰到这样的问题，加 v 只会告诉你是上传版本号信息与 releases 版本号不对应，很郁闷，还好我机智，对照其他第三方看看是哪里的问题，最后发现是因为 v；<br>
2）若在安装第三方出现 [!] Unable to find a specification for SGQRCode 时，在终端中先输入 pod repo remove master；执行完毕后再输入 pod setup 即可

## 2、执行pod search SGQRCode时，提示如下信息
[!] Unable to find a pod with name, author, summary, or description matching `SGQRCode`
解决方法：
删除Cocoapods的索引，然后重新search
rm ~/Library/Caches/CocoaPods/search_index.json

## 3、执行pod install时，提示如下信息
The version of CocoaPods used to generate the lockfile (1.1.1) is higher than the version of the current executable (1.0.0). Incompatibility issues may arise.

这是因为当前CocoaPods版本低了

解决方法：
执行：用pod repo update 命令更新资源库即可；有时候可能也不能更新成功，然后我试了这个指令 sudo gem install cocoapods --pre，把cocoapods都更新了，在输入pod install