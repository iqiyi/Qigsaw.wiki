## Gradle 构建参数说明

参数                                 | 默认指    |  说明
------------------------------      | -------- | ---
oldApk                              | null     | 基准包路径，当插件更新时，必须配置
restrictWorkProcessesForSplits      | null     | 限制插件运行的进程，如果配置插件名，插件将运行在其AndroidManifest文件声明的所有进程。否则，将运行在所有进程 |
splitInfoVersion                    | 1.0.0    | 插件信息 JSON 文件版本号，当插件更新时，必须修改其值   |
applyMapping                        | null     |  上一次构建所生成的 mapping 文件，当插件更新时，必须配置  |
releaseSplitApk                     | false    |   决定动态插件在编译期间是否上传 CDN，推荐 Debug 阶段为 false，Release阶段为true |

> 插件是否上传 CDN，由两个因素解决。一是 `releaseSplitApk` 必须设置为 true，二是插件 AndroidManifest 文件`onDemand` 熟悉设置为 true。

## Gradle 构建命令

`qigsawAssembleDebug`: Qigsaw 提供的 Debug 阶段构建命令，依赖于 `assembleDebug`。

`qigsawAssembleRelease`: Qigsaw 提供的 Release 阶段建构命令，依赖于 `assembleRelease`。