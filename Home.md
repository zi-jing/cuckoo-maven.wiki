# What and Why?
CuckooMaven是一个以Github Pages驱动的maven仓库，用于分发Cuckoo Dev Team的类库。

它使用[CuckooGradle](https://github.com/zi-jing/CuckooGradle)来生成一个自定义的Json文件(`artifacts.json`)以便于其他程序解析。

# 接入指南
## 引入CuckooGradle
在你的`build.gradle`中应用CuckooGradle插件:
```
plugins {
    id 'com.github.zi_jing.cuckoogradle' version '1.0.1'
}
```
注意：插件仅支持Gradle 4.1或更高版本

## 配置CuckooGradle
在配置之前请确保你的`build.gradle`中设置了`version`、`group`、`archivesBaseName`和`description`字段的值。
示例：
```
version = '1.0.1'
group = 'com.example.examplelib'
archivesBaseName = 'ExampleLib'
description = 'An example library'
```
在你的`build.gradle`中添加以下代码:
```
CuckooGradle {
    mcVersion = '1.12.2'
}
```
其中`mcVersion`字段为你的库所支持的Minecraft版本，理论上支持任何字符串(包括空字符串)，但请不要那么做，请使用Minecraft官方版本命名。

## 配置CuckooMaven
将这个仓库(cuckoo-maven)clone到本地，然后编辑你的项目根目录中的`gradle.properties`文件(如果没有则创建)：
```
localPublishMavenPath=D:/repos/cuckoo-maven/maven
```
`localPublishMavenPath`的值即为你clone到的目录中的`maven`目录路径，这个目录里通常包含`artifacts.json`、`index.html`、`main.css`、`main.js`、`planks_spruce.png`等文件，如果你看到了这些文件则说明你的路径正确。

## 应用CuckooMaven中的库