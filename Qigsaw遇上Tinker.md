## Qigsaw遇上Tinker的注意事项

国内很多App都接入Tinker，因此很多朋友都会问，Qigsaw能否和Tinker兼容。

Qigsaw和Tinker能一起友好协作，但需要需要Tinker版本支持`AAPT2`。另外通过Tinker还能够更新Qigsaw插件，在[爱奇艺重磅开源基于Android-App-Bundle动态化方案Qigsaw](https://github.com/iqiyi/Qigsaw/wiki/%E7%88%B1%E5%A5%87%E8%89%BA%E9%87%8D%E7%A3%85%E5%BC%80%E6%BA%90%E5%9F%BA%E4%BA%8EAndroid-App-Bundle%E5%8A%A8%E6%80%81%E5%8C%96%E6%96%B9%E6%A1%88Qigsaw)文章中有相关介绍。

Qigsaw-Gradle-Plugin会将Qigsaw相关Gradle项目配置信息注入至App工程的`BuildConfig`中，如下。

```
public final class BuildConfig {
    public static final boolean DEBUG = Boolean.parseBoolean("true");
    public static final String APPLICATION_ID = "com.iqiyi.qigsaw.sample";
    public static final String BUILD_TYPE = "debug";
    public static final String FLAVOR = "";
    public static final int VERSION_CODE = 271;
    public static final String VERSION_NAME = "1.0.0";
    /**
     * split-info版本号。
     */
    public static final String DEFAULT_SPLIT_INFO_VERSION = "1.0.0_1.0.0";
    /**
     * qigsawId，用于匹配split apks和base apk关系。
     * 其规则是app版本号加上当前git的commit id。
     */
    public static final String QIGSAW_ID = "1.0.0_ddddf54";
    /**
     * 记录所有split名字。
     */
    public static final String[] DYNAMIC_FEATURES = {"java", "assets", "native"};
}

```

因此，`BuildConfig`在Tinker Patch打包过程中内容会被改变，所以你需要忽略`BuildConfig`内容改变。在Tinker Gradle文件增加如下配置。

```
        dex {
            /**
             * optional，default 'jar'
             * only can be 'raw' or 'jar'. for raw, we would keep its original format
             * for jar, we would repack dexes with zip format.
             * if you want to support below 14, you must use jar
             * or you want to save rom or check quicker, you can use raw mode also
             */
            dexMode = "jar"

            /**
             * necessary，default '[]'
             * what dexes in apk are expected to deal with tinkerPatch
             * it support * or ? pattern.
             */
            pattern = ["classes*.dex",
                       "assets/secondary-dex-?.jar"]
            /**
             * necessary，default '[]'
             * Warning, it is very very important, loader classes can't change with patch.
             * thus, they will be removed from patch dexes.
             * you must put the following class into main dex.
             * Simply, you should add your own application {@code tinker.sample.android.SampleApplication}
             * own tinkerLoader, and the classes you use in them
             *
             */
            loader = ["${yourPackageNameInAppManifestFile}.BuildConfig"
            ]
        }
```

在`loader`配置`${yourPackageNameInAppManifestFile}.BuildConfig`类，`yourPackageNameInAppManifestFile`指的是您app工程manifest文件所声名的包名。
