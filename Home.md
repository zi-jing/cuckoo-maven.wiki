# 注意：CuckooGradle插件已发布，正在等待Gradle插件中心审核，暂时不可用
# What and Why?
CuckooMaven是一个以Github Pages驱动的maven仓库，用于分发Cuckoo Dev Team的类库。

它使用[CuckooGradle](https://github.com/zi-jing/CuckooGradle)来生成一个自定义的Json文件(`artifacts.json`)以便于其他程序解析。

# 接入指南
## 引入CuckooGradle插件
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

## 使用、测试和发布
### 发布配置
在你的库的`build.gradle`中添加以下代码：
```
// 用于生成javadoc
task javadocJar(type: Jar, dependsOn: javadoc) {
    from javadoc.destinationDir
    classifier 'javadoc'
}

// 指定build任务要生成哪些归档
artifacts {
    archives jar
    archives sourceJar
    archives javadocJar
}

// 发布配置
publishing {
    publications {
        testLib(MavenPublication) { // testLib可以换成你的项目名字
            artifact jar
            artifact sourceJar
            artifact javadocJar
            pom {
                groupId = project.group
                artifactId = archivesBaseName
                version = project.version
                description = project.description
            }
        }
    }
    repositories {
        if (project.hasProperty('localPublishMavenPath')) {
            maven {
                name = 'CuckooMaven'
                url = uri(project.properties.localPublishMavenPath)
            }
        }
    }
}

publish.dependsOn generateArtifactsJson
```
推荐再加入以下代码来强制使用UTF-8构建：
```
javadoc.options.encoding = 'UTF-8'
compileJava.options.encoding = 'UTF-8'
tasks.withType(JavaCompile) {
    options.encoding = 'UTF-8'
}
```

## 在其他项目使用你的库
编辑`build.gradle`中的`repositories`块，在开头添加`mavenLocal()`，在结尾添加
```
maven { url = 'https://zi-jing.github.io/cuckoo-maven/maven' }
```
示例：
```
repositories {
    mavenLocal() // 这个是用来方便测试的
    jcenter()
    maven { url = 'https://zi-jing.github.io/cuckoo-maven/maven' }
}
```
然后，在`dependencies`块中添加你需要的库。

## 测试你的库
在你的库项目中执行`publishToMavenLocal`任务，此时本地其他使用了这个库的项目都将使用你刚刚在本地构建的库(因为第一仓库被设成了`mavenLocal()`)

此时你就可以在其他mod项目中测试你的库了。

## 发布你的库
### **注意：在发布之前必须要自增版本号**
在你的库项目中执行`publish`任务，该库的所有归档以及所需文件都将自动生成。此时在Git中将你的更改commit并push即可上传至远程仓库。