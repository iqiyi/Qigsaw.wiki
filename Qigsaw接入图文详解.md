## 接入步骤

新建名为`qigsaw_sample`的Project，如果接入已有项目，此步骤省略。

![1_new_project.png](./images/1_new_project.png)

---

新建dynamic feature模块，`File`->`New`->`New Module`->`Dynamic Feature Module`，输入相关配置信息完成插件创建。

![2_dynamicFeature.png](./images/2_dynamicFeature.png)

---

在`app/build.gradle`中会生成`dynamicFeatures`数组，记录所有插件名称。

![3_dynamicFeature.png](./images/3_dynamicFeature.png)

---

在你项目根目录下的build.gradle文件中增加qigsaw-gradle-plugin作为依赖。

![4_引入qigsaw依赖.png](./images/4_classpath_qigsaw.png)

---

在`app/build.gradle`应用`com.iqiyi.qigsaw.application`插件，并引入`qigsaw-core-library`依赖。

![5_应用插件.png](./images/5_apply_plugin.png)

---

创建名为qigsaw的文档目录，用于插件热更新时旧产物存放目录。

![6_创建qigsaw文件夹.png](./images/6_create_qigsaw_file.png)

---

在`app/build.gradle`中配置`qigsawSplit`，其中`oldApk`和`applyMapping`中配置的文件存放至`qigsaw`目录。

![7_qigsawSplit配置.png](./images/7_qigsawSplit.png)

> 插件是否上传 CDN，由两个因素解决。一是 `releaseSplitApk` 必须设置为 true，二是插件 AndroidManifest 文件`onDemand` 熟悉设置为 true。

---

在`dynamicFeature/build.gradle`中应用qigsaw动态化插件。

![13_应用qigsaw_dynamicFeature.png](./images/13_apply_qigsaw_dynamicfeature.png)

---

## 实现步骤

自定义qigsaw上传插件，开发者可直接将`qigsaw-android-sample`中 [buildSrc](https://github.com/iqiyi/Qigsaw/tree/master/qigsaw-android-sample/buildSrc) 模块拷贝至你的项目中。

![10_自定义上传插件.png](./images/10_custom_upload.png)

---

实现Downloader接口。

`qigsaw-android-sample`中[Downloader](https://github.com/iqiyi/Qigsaw/tree/master/downloader)是依据[流利说FileDownloader](https://github.com/lingochamp/FileDownloader)实现地组下载器，用于下载插件，qigsaw已经提供`Downloader`接口，开发者只需实现该接口即可，Downloader需具有以下功能。

1. sessionId唯一标识组任务。
2. 支持组任务下载，取消组任务。
3. 所有文件下载完成算作一次任务成功，下载过程中能返回所有已下载文件大小。
4. 根据sessionId，能查询组任务下载状态。
5. 能够设置组任务下载优先级，用于立即或延时安装插件。
6. 如果文件已经下载，则不再下载。

![15_sampleDownloader.png](./images/15_sampleDownloader.png)

---

在app中加载并调用dynamicFeature中的Activity，具体实现可参照[QigsawInstaller](https://github.com/iqiyi/Qigsaw/blob/master/app/src/main/java/com/iqiyi/qigsaw/sample/QigsawInstaller.java)或者[playcore](https://developer.android.com/guide/app-bundle/playcore)。

![16_mainActivity.png](./images/16_mainActivity.png)

---

自定义Application，对qigsaw进行各项初始化配置等。

![17_qigsawApplication.png](./images/17_qigsawApplication.png)

---

在上面步骤中配置了qigsaw打包插件就可在gradle侧边栏中看到qigsaw提供的打包命令。

![18_qigsaw打包.png](./images/18_qigsawAssemble.png)

---

通过`qigsawAssembleDebug`或`qigsawAssembleRelease`命令打包会生成文件名前缀为`qigsaw`的JSON文件。如下图。该JSON文件记录插件信息，包括插件名、下载地址，插件大小等。

![19_打包产物.png](./images/19_assemble_product.png)


在开发过程中，你也可以直接点击`Run`按钮，此方式执行的是Android App Bundle提供的多APK工作流程，Qigsaw-Gradle-Plugin不会参与APK编译过程。


---

安装成功后界面如下（如果开发者未上传插件，则插件将会内置）。

![20_成功界面.gif](./images/20_completely.gif)
