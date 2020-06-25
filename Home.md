~~什么你还在用Eclipse编辑gradle脚本? 快来用idea啊(逃~~
# What and Why?
CuckooMaven是一个以Github Pages驱动的maven仓库，用于分发Cuckoo Dev Team的类库。

它使用[CuckooGradle](https://github.com/zi-jing/CuckooGradle)来生成一个自定义的Json文件(`artifacts.json`)以便于其他程序解析。

# 接入指南
## 引入CuckooGradle插件
在你的`build.gradle`中应用CuckooGradle插件:
```groovy
plugins {
    id 'com.github.zi_jing.cuckoogradle' version '1.0.1'
}
```
**注意：插件仅支持Gradle 4.1或更高版本**

## 配置CuckooGradle
在配置之前请确保你的`build.gradle`中设置了`version`、`group`、`archivesBaseName`和`description`字段的值。
示例：
```groovy
version = '1.0.1'
group = 'com.example.examplelib'
archivesBaseName = 'ExampleLib'
description = 'An example library'
```
在你的`build.gradle`中添加以下代码:
```groovy
CuckooGradle {
    mcVersion = '1.12.2'
}
```
其中`mcVersion`字段为你的库所支持的Minecraft版本，理论上支持任何字符串(包括空字符串)，但请不要那么做，请使用**Minecraft官方版本命名**。

## 配置CuckooMaven
将这个仓库(cuckoo-maven)clone到本地，然后编辑你的**项目根目录**中的`gradle.properties`文件(如果没有则创建)：
```properties
localPublishMavenPath=D:/repos/cuckoo-maven/maven
```
`localPublishMavenPath`的值即为你clone到的目录中的`maven`目录路径，这个目录里通常包含`artifacts.json`、`index.html`、`main.css`、`main.js`、`planks_spruce.png`等文件，如果你看到了这些文件则说明你的路径正确。

# 使用、测试和发布
## 基本构建/发布配置
在你的库的`build.gradle`中添加以下代码：
```groovy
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
```groovy
javadoc.options.encoding = 'UTF-8'
compileJava.options.encoding = 'UTF-8'
tasks.withType(JavaCompile) {
    options.encoding = 'UTF-8'
}
```

## 在其他项目使用你的库

编辑`build.gradle`中的`repositories`块，在结尾添加以下内容
```groovy
maven { url = 'https://zi-jing.github.io/cuckoo-maven/maven' }
```
示例：
```groovy
repositories {
    mavenLocal()
    jcenter()
    maven { url = 'https://zi-jing.github.io/cuckoo-maven/maven' }
}
```
然后，在`dependencies`块中添加你需要的库。

## 测试你的库

### 简单粗暴的方法

在使用了这个库的测试项目中，编辑`build.gradle`中的`repositories`块，在最前面添加`mavenLocal()`仓库。测试时，在你的库项目中执行`publishToMavenLocal`任务，此时本地其他使用了这个库的项目都将使用你刚刚在本地构建的库(因为第一仓库被设成了`mavenLocal()`)

此时，其他项目会使用你刚刚发布到本地的库，正常启动即可。

### 正确操作

上文提到的“简单粗暴的方法”虽然简单，但它有很多弊端（例如**无法方便地进行调试，无法随时修改代码**等）。下面我们将介绍测试依赖库的正确操作。

要解决上面方法的弊端，我们必须要**将我们的项目和依赖库项目放到一起**，但我们又**不能直接定义多项目构建**（因为依赖库项目本身并不是我们项目的一部分，仅仅存在二进制依赖性；并且其他人在clone了我们项目的仓库后**必须能够直接使用`gradlew build`一步完成构建，我们不应该强迫别人为了构建自己的项目来按照某一特定的规则clone多个仓库**）

为了把两个项目放在一起且**不产生项目依赖关系**，我们可以使用Gradle的新特性——**复合构建（Composite Builds）**。

[Gradle复合构建官方教程](https://docs.gradle.org/4.10.3/userguide/composite_builds.html)

**注意：建议在Gradle 4.10或更高版本使用此功能。由于1.12.2版本的Forge MDK中默认Gradle版本为2.3，我们需要手动升级Gradle版本，升级方法此处不再赘述。**

**Gradle使用小提示**：`gradle.properties`文件是供用户配置那些**不能跨设备使用的设置以及密码等隐私内容**，**不应被包含到git仓库中**，如果它没有被git忽略，请在`.gitignore`中忽略该文件。

在浏览Gradle复合构建教程后我们可以发现，定义复合构建有两种方法：

- [通过添加`--include-build`参数定义复合构建](https://docs.gradle.org/4.10.3/userguide/composite_builds.html#command_line_composite)
- [通过Settings定义复合构建](https://docs.gradle.org/4.10.3/userguide/composite_builds.html#settings_defined_composite)

由于添加命令行参数的方法无法与IDE交互，我们必须使用Settings来定义复合构建。



编辑项目根目录下的`settings.gradle`文件（如果没有则创建），添加以下内容：

```groovy
rootProject.name = 'CuckooLib'

Properties properties = new Properties()
String includeBuildPropKey = 'SomeLibraryIncludeBuildPath'
File propFile = new File(rootProject.projectDir.getPath() + File.separator + 'gradle.properties')
if (propFile.exists()) {
    properties.load(new StringReader(propFile.text))
}

if (properties.containsKey(includeBuildPropKey)) {
    includeBuild(properties.getProperty(includeBuildPropKey))
}
```

下面我们来解读这段代码：

第一行很容易理解，它就是指定了项目的名字，复合构建要求**每个项目的名称必须被显式定义**。

然后我们会看到一段读取`gradle.properties`的代码，但为什么不直接调用`rootProject.properties`呢？

当你直接调用`rootProject.properties`的时候，你会发现它**并不是`gradle.properties`中的properties，而是项目本身的属性**；因此要读取`gradle.properties`还是得手动操作。

最后，如果`gradle.properties`中有`CuckooGradleIncludeBuildPath`这个键的话，则包含这个项目（这个键的名字可以根据实际情况修改）。

如果有多个要包含的依赖项的话，方法也是大同小异的，此处不再赘述。

**Gradle使用小提示**：`includeBuild()`方法**只能在`settings.gradle`中使用**，参数为一个字符串，内容为要包含的项目路径。



接下来，我们编辑项目根目录下的`gradle.properties`文件，添加上述代码中指定的键：

```properties
CuckooGradleIncludeBuildPath=../TestLibrary
```

保存文件后，在IDE中刷新Gradle项目，即可看到依赖库项目已经被包含到了主项目中，运行时主项目中相应的依赖会自动被替换为依赖库项目。

如果运行时你的依赖并没有被替换，可以试试[手动指定哪些依赖应该被替换](https://docs.gradle.org/4.10.3/userguide/composite_builds.html#included_build_declaring_substitutions)。



**后记**：**使用复合构建时要遵循一个原则：复合构建应该作为一个可选设置存在（例如上文示例代码中的那些条件判断就是为此编写的），且路径等参数应该让用户自由设置（使用`gradle.properties`），我们应该允许用户在不设置复合构建的情况下构建项目。当然，我们最好在项目Wiki或README中写明如何通过编辑`gradle.properties`来设置各个可选项。**

## 发布你的库
### **注意：在发布之前必须要自增版本号**
在你的库项目中执行`publish`任务，该库的所有归档以及所需文件都将自动生成。此时在Git中将你的更改commit并push即可上传至远程仓库。