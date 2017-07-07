有些小伙伴想下载并自行install 进行研究, 你需要执行以下4个步骤:

## 1. 下载 feilong-platform

git clone https://github.com/venusdrogon/feilong-platform.git --depth 1

```bat
➜  test git clone https://github.com/venusdrogon/feilong-platform.git --depth 1
Cloning into 'feilong-platform'...
remote: Counting objects: 9, done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 9 (delta 0), reused 6 (delta 0), pack-reused 0
Unpacking objects: 100% (9/9), done.
```

## 2. install feilong-platform

mvn install -f feilong-platform/pom.xml

```bat

➜  test mvn install -f feilong-platform/pom.xml
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building feilong-platform 1.10.4-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] --- maven-resources-plugin:3.0.2:resources (default-resources) @ parent ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory /Users/feilong/workspace/test/feilong-platform/src/main/resources
[INFO]
[INFO] --- native2ascii-maven-plugin:1.0-beta-1:native2ascii (native2ascii) @ parent ---
[INFO]
[INFO] --- maven-resources-plugin:3.0.2:testResources (default-testResources) @ parent ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory /Users/feilong/workspace/test/feilong-platform/src/test/resources
[INFO]
[INFO] >>> maven-source-plugin:3.0.1:jar (attach-sources) > generate-sources @ parent >>>
[INFO]
[INFO] <<< maven-source-plugin:3.0.1:jar (attach-sources) < generate-sources @ parent <<<
[INFO]
[INFO]
[INFO] --- maven-source-plugin:3.0.1:jar (attach-sources) @ parent ---
[INFO]
[INFO] --- maven-install-plugin:2.5.2:install (default-install) @ parent ---
[INFO] Installing /Users/feilong/workspace/test/feilong-platform/pom.xml to /Users/feilong/Development/repository/com/feilong/platform/parent/1.10.4-SNAPSHOT/parent-1.10.4-SNAPSHOT.pom
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 0.930 s
[INFO] Finished at: 2017-07-05T14:57:14+08:00
[INFO] Final Memory: 10M/245M
[INFO] ------------------------------------------------------------------------
```

## 3. 下载 feilong-taglib

git clone https://github.com/venusdrogon/feilong-taglib.git --depth 1

```bat
➜  test git clone https://github.com/venusdrogon/feilong-taglib.git --depth 1
Cloning into 'feilong-taglib'...
remote: Counting objects: 154, done.
remote: Compressing objects: 100% (127/127), done.
remote: Total 154 (delta 35), reused 74 (delta 15), pack-reused 0
Receiving objects: 100% (154/154), 131.91 KiB | 32.00 KiB/s, done.
Resolving deltas: 100% (35/35), done.
```

## 4. install feilong-taglib

mvn install -f feilong-taglib/pom.xml

```bat

➜  test mvn install -f feilong-taglib/pom.xml
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building feilong-taglib 1.10.4-SNAPSHOT
[INFO] ------------------------------------------------------------------------
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core/1.10.4-SNAPSHOT/maven-metadata.xml
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core/1.10.4-SNAPSHOT/maven-metadata.xml (1.2 kB at 229 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core/1.10.4-SNAPSHOT/feilong-core-1.10.4-20170704.190151-1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core/1.10.4-SNAPSHOT/feilong-core-1.10.4-20170704.190151-1.pom (7.2 kB at 4.4 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-servlet/1.10.4-SNAPSHOT/maven-metadata.xml
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-servlet/1.10.4-SNAPSHOT/maven-metadata.xml (1.0 kB at 535 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-servlet/1.10.4-SNAPSHOT/feilong-servlet-1.10.4-20170704.190812-1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-servlet/1.10.4-SNAPSHOT/feilong-servlet-1.10.4-20170704.190812-1.pom (2.6 kB at 1.3 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-jsonlib/1.10.4-SNAPSHOT/maven-metadata.xml
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-jsonlib/1.10.4-SNAPSHOT/maven-metadata.xml (1.2 kB at 582 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-jsonlib/1.10.4-SNAPSHOT/feilong-tools-jsonlib-1.10.4-20170704.190308-1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-jsonlib/1.10.4-SNAPSHOT/feilong-tools-jsonlib-1.10.4-20170704.190308-1.pom (3.4 kB at 1.9 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-velocity/1.10.4-SNAPSHOT/maven-metadata.xml
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-velocity/1.10.4-SNAPSHOT/maven-metadata.xml (1.0 kB at 593 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-velocity/1.10.4-SNAPSHOT/feilong-tools-velocity-1.10.4-20170704.202958-1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-velocity/1.10.4-SNAPSHOT/feilong-tools-velocity-1.10.4-20170704.202958-1.pom (3.0 kB at 1.3 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/parent/1.10.4-SNAPSHOT/maven-metadata.xml
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/parent/1.10.4-SNAPSHOT/maven-metadata.xml (611 B at 362 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/parent/1.10.4-SNAPSHOT/parent-1.10.4-20170704.202632-1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/parent/1.10.4-SNAPSHOT/parent-1.10.4-20170704.202632-1.pom (2.0 kB at 1.2 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-barcode/1.10.4-SNAPSHOT/maven-metadata.xml
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-barcode/1.10.4-SNAPSHOT/maven-metadata.xml (1.0 kB at 596 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-barcode/1.10.4-SNAPSHOT/feilong-tools-barcode-1.10.4-20170704.203437-1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-barcode/1.10.4-SNAPSHOT/feilong-tools-barcode-1.10.4-20170704.203437-1.pom (1.5 kB at 920 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-io/1.10.4-SNAPSHOT/maven-metadata.xml
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-io/1.10.4-SNAPSHOT/maven-metadata.xml (998 B at 602 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-io/1.10.4-SNAPSHOT/feilong-io-1.10.4-20170704.190515-1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-io/1.10.4-SNAPSHOT/feilong-io-1.10.4-20170704.190515-1.pom (2.0 kB at 1.2 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core-extension/1.10.4-SNAPSHOT/maven-metadata.xml
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core-extension/1.10.4-SNAPSHOT/maven-metadata.xml (1.0 kB at 486 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core-extension/1.10.4-SNAPSHOT/feilong-core-extension-1.10.4-20170704.190615-1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core-extension/1.10.4-SNAPSHOT/feilong-core-extension-1.10.4-20170704.190615-1.pom (1.9 kB at 858 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-accessor/1.10.4-SNAPSHOT/maven-metadata.xml
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-accessor/1.10.4-SNAPSHOT/maven-metadata.xml (1.0 kB at 536 B/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-accessor/1.10.4-SNAPSHOT/feilong-accessor-1.10.4-20170704.190910-1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-accessor/1.10.4-SNAPSHOT/feilong-accessor-1.10.4-20170704.190910-1.pom (1.4 kB at 627 B/s)
Downloading: https://repo1.maven.org/maven2/com/feilong/test/feilong-common-test/1.10.1/feilong-common-test-1.10.1.pom
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/test/feilong-common-test/1.10.1/feilong-common-test-1.10.1.pom
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/test/feilong-common-test/1.10.1/feilong-common-test-1.10.1.pom (5.1 kB at 3.1 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core/1.10.4-SNAPSHOT/feilong-core-1.10.4-20170704.190151-1.jar
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-servlet/1.10.4-SNAPSHOT/feilong-servlet-1.10.4-20170704.190812-1.jar
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-jsonlib/1.10.4-SNAPSHOT/feilong-tools-jsonlib-1.10.4-20170704.190308-1.jar
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-velocity/1.10.4-SNAPSHOT/feilong-tools-velocity-1.10.4-20170704.202958-1.jar
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-barcode/1.10.4-SNAPSHOT/feilong-tools-barcode-1.10.4-20170704.203437-1.jar
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-velocity/1.10.4-SNAPSHOT/feilong-tools-velocity-1.10.4-20170704.202958-1.jar (7.0 kB at 2.0 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-io/1.10.4-SNAPSHOT/feilong-io-1.10.4-20170704.190515-1.jar
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-jsonlib/1.10.4-SNAPSHOT/feilong-tools-jsonlib-1.10.4-20170704.190308-1.jar (20 kB at 4.9 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-accessor/1.10.4-SNAPSHOT/feilong-accessor-1.10.4-20170704.190910-1.jar
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-servlet/1.10.4-SNAPSHOT/feilong-servlet-1.10.4-20170704.190812-1.jar (41 kB at 9.9 kB/s)
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core-extension/1.10.4-SNAPSHOT/feilong-core-extension-1.10.4-20170704.190615-1.jar
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/tools/feilong-tools-barcode/1.10.4-SNAPSHOT/feilong-tools-barcode-1.10.4-20170704.203437-1.jar (7.7 kB at 1.9 kB/s)
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-accessor/1.10.4-SNAPSHOT/feilong-accessor-1.10.4-20170704.190910-1.jar (7.6 kB at 1.4 kB/s)
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-io/1.10.4-SNAPSHOT/feilong-io-1.10.4-20170704.190515-1.jar (31 kB at 5.5 kB/s)
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core/1.10.4-SNAPSHOT/feilong-core-1.10.4-20170704.190151-1.jar (108 kB at 19 kB/s)
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/platform/feilong-core-extension/1.10.4-SNAPSHOT/feilong-core-extension-1.10.4-20170704.190615-1.jar (28 kB at 4.7 kB/s)
Downloading: https://repo1.maven.org/maven2/com/feilong/test/feilong-common-test/1.10.1/feilong-common-test-1.10.1.jar
Downloading: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/test/feilong-common-test/1.10.1/feilong-common-test-1.10.1.jar
Downloaded: https://raw.github.com/venusdrogon/feilong-platform/repository/com/feilong/test/feilong-common-test/1.10.1/feilong-common-test-1.10.1.jar (23 kB at 10 kB/s)
[INFO]
[INFO] --- maven-resources-plugin:3.0.2:resources (default-resources) @ feilong-taglib ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Copying 11 resources
[INFO]
[INFO] --- maven-compiler-plugin:3.6.1:compile (default-compile) @ feilong-taglib ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 61 source files to /Users/feilong/workspace/test/feilong-taglib/target/classes
[INFO] /Users/feilong/workspace/test/feilong-taglib/src/main/java/com/feilong/taglib/display/breadcrumb/BreadCrumbTag.java: 某些输入文件使用了未经检查或不安全的操作。
[INFO] /Users/feilong/workspace/test/feilong-taglib/src/main/java/com/feilong/taglib/display/breadcrumb/BreadCrumbTag.java: 有关详细信息, 请使用 -Xlint:unchecked 重新编译。
[INFO]
[INFO] --- native2ascii-maven-plugin:1.0-beta-1:native2ascii (native2ascii) @ feilong-taglib ---
[INFO] Includes: [classes\**/*.properties, test-classes\**/*.properties]
[INFO] Excludes: []
[INFO] Processing /Users/feilong/workspace/test/feilong-taglib/target/classes/config/feilong-velocity.properties
[INFO] Processing /Users/feilong/workspace/test/feilong-taglib/target/classes/config/httpconcat.properties
[INFO] Processing /Users/feilong/workspace/test/feilong-taglib/target/classes/messages/feilong-pager.properties
[INFO] Processing /Users/feilong/workspace/test/feilong-taglib/target/classes/messages/feilong-pager_en_US.properties
[INFO] Processing /Users/feilong/workspace/test/feilong-taglib/target/classes/messages/feilong-pager_zh_CN.properties
[INFO]
[INFO] --- maven-resources-plugin:3.0.2:testResources (default-testResources) @ feilong-taglib ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Copying 4 resources
[INFO]
[INFO] --- maven-compiler-plugin:3.6.1:testCompile (default-testCompile) @ feilong-taglib ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 25 source files to /Users/feilong/workspace/test/feilong-taglib/target/test-classes
[INFO] /Users/feilong/workspace/test/feilong-taglib/src/test/java/com/feilong/taglib/display/sitemap/SiteMapURL.java: 某些输入文件使用或覆盖了已过时的 API。
[INFO] /Users/feilong/workspace/test/feilong-taglib/src/test/java/com/feilong/taglib/display/sitemap/SiteMapURL.java: 有关详细信息, 请使用 -Xlint:deprecation 重新编译。
[INFO] /Users/feilong/workspace/test/feilong-taglib/src/test/java/com/feilong/taglib/display/pager/PagerCachePerformanceTest.java: 某些输入文件使用了未经检查或不安全的操作。
[INFO] /Users/feilong/workspace/test/feilong-taglib/src/test/java/com/feilong/taglib/display/pager/PagerCachePerformanceTest.java: 有关详细信息, 请使用 -Xlint:unchecked 重新编译。
[INFO]
[INFO] --- maven-surefire-plugin:2.20:test (default-test) @ feilong-taglib ---
[INFO]
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.feilong.taglib.FeiLongTaglibSuiteTests
[INFO] Tests run: 21, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.234 s - in com.feilong.taglib.FeiLongTaglibSuiteTests
[INFO]
[INFO] Results:
[INFO]
[INFO] Tests run: 21, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO]
[INFO] --- maven-jar-plugin:2.6:jar (default-jar) @ feilong-taglib ---
[INFO] Building jar: /Users/feilong/workspace/test/feilong-taglib/target/feilong-taglib-1.10.4-SNAPSHOT.jar
[INFO]
[INFO] >>> maven-source-plugin:3.0.1:jar (attach-sources) > generate-sources @ feilong-taglib >>>
[INFO]
[INFO] <<< maven-source-plugin:3.0.1:jar (attach-sources) < generate-sources @ feilong-taglib <<<
[INFO]
[INFO]
[INFO] --- maven-source-plugin:3.0.1:jar (attach-sources) @ feilong-taglib ---
[INFO] Building jar: /Users/feilong/workspace/test/feilong-taglib/target/feilong-taglib-1.10.4-SNAPSHOT-sources.jar
[INFO]
[INFO] --- maven-install-plugin:2.5.2:install (default-install) @ feilong-taglib ---
[INFO] Installing /Users/feilong/workspace/test/feilong-taglib/target/feilong-taglib-1.10.4-SNAPSHOT.jar to /Users/feilong/Development/repository/com/feilong/platform/feilong-taglib/1.10.4-SNAPSHOT/feilong-taglib-1.10.4-SNAPSHOT.jar
[INFO] Installing /Users/feilong/workspace/test/feilong-taglib/pom.xml to /Users/feilong/Development/repository/com/feilong/platform/feilong-taglib/1.10.4-SNAPSHOT/feilong-taglib-1.10.4-SNAPSHOT.pom
[INFO] Installing /Users/feilong/workspace/test/feilong-taglib/target/feilong-taglib-1.10.4-SNAPSHOT-sources.jar to /Users/feilong/Development/repository/com/feilong/platform/feilong-taglib/1.10.4-SNAPSHOT/feilong-taglib-1.10.4-SNAPSHOT-sources.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 54.164 s
[INFO] Finished at: 2017-07-05T14:59:34+08:00
[INFO] Final Memory: 31M/304M
[INFO] ------------------------------------------------------------------------

```

## 5. settings.xml 镜像

如果你配置了 镜像, 比如 aliyun

```XML
<mirrors>
	<mirror>
		<mirrorOf>*</mirrorOf>

		<id>alimaven</id>
		<name>aliyun maven</name>
		<url>http://maven.aliyun.com/nexus/content/groups/public/</url>
	</mirror>
</mirrors>
```

那么在执行 `mvn install -f feilong-taglib/pom.xml` 会出错, 以下是大致的错误信息


```bat

➜  test mvn install -f feilong-taglib/pom.xml  
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building feilong-taglib 1.10.4-SNAPSHOT
[INFO] ------------------------------------------------------------------------
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-core/1.10.4-SNAPSHOT/maven-metadata.xml
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-core/1.10.4-SNAPSHOT/feilong-core-1.10.4-SNAPSHOT.pom
[WARNING] The POM for com.feilong.platform:feilong-core:jar:1.10.4-SNAPSHOT is missing, no dependency information available
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-servlet/1.10.4-SNAPSHOT/maven-metadata.xml
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-servlet/1.10.4-SNAPSHOT/feilong-servlet-1.10.4-SNAPSHOT.pom

[WARNING] The POM for com.feilong.platform:feilong-servlet:jar:1.10.4-SNAPSHOT is missing, no dependency information available
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/tools/feilong-tools-velocity/1.10.4-SNAPSHOT/maven-metadata.xml
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/tools/feilong-tools-velocity/1.10.4-SNAPSHOT/feilong-tools-velocity-1.10.4-SNAPSHOT.pom

[WARNING] The POM for com.feilong.platform.tools:feilong-tools-velocity:jar:1.10.4-SNAPSHOT is missing, no dependency information available
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/tools/feilong-tools-barcode/1.10.4-SNAPSHOT/maven-metadata.xml
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/tools/feilong-tools-barcode/1.10.4-SNAPSHOT/feilong-tools-barcode-1.10.4-SNAPSHOT.pom

[WARNING] The POM for com.feilong.platform.tools:feilong-tools-barcode:jar:1.10.4-SNAPSHOT is missing, no dependency information available
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-accessor/1.10.4-SNAPSHOT/maven-metadata.xml
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-accessor/1.10.4-SNAPSHOT/feilong-accessor-1.10.4-SNAPSHOT.pom

[WARNING] The POM for com.feilong.platform:feilong-accessor:jar:1.10.4-SNAPSHOT is missing, no dependency information available
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-core-extension/1.10.4-SNAPSHOT/maven-metadata.xml
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-core-extension/1.10.4-SNAPSHOT/feilong-core-extension-1.10.4-SNAPSHOT.pom

[WARNING] The POM for com.feilong.platform:feilong-core-extension:jar:1.10.4-SNAPSHOT is missing, no dependency information available
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/test/feilong-common-test/1.10.1/feilong-common-test-1.10.1.pom

[WARNING] The POM for com.feilong.test:feilong-common-test:jar:1.10.1 is missing, no dependency information available
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-core/1.10.4-SNAPSHOT/feilong-core-1.10.4-SNAPSHOT.jar
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-servlet/1.10.4-SNAPSHOT/feilong-servlet-1.10.4-SNAPSHOT.jar
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/tools/feilong-tools-velocity/1.10.4-SNAPSHOT/feilong-tools-velocity-1.10.4-SNAPSHOT.jar
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/tools/feilong-tools-barcode/1.10.4-SNAPSHOT/feilong-tools-barcode-1.10.4-SNAPSHOT.jar
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-accessor/1.10.4-SNAPSHOT/feilong-accessor-1.10.4-SNAPSHOT.jar
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/platform/feilong-core-extension/1.10.4-SNAPSHOT/feilong-core-extension-1.10.4-SNAPSHOT.jar
Downloading: http://maven.aliyun.com/nexus/content/groups/public/com/feilong/test/feilong-common-test/1.10.1/feilong-common-test-1.10.1.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 13.011 s
[INFO] Finished at: 2017-07-08T02:01:25+08:00
[INFO] Final Memory: 11M/309M
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal on project feilong-taglib: Could not resolve dependencies for project com.feilong.platform:feilong-taglib:jar:1.10.4-SNAPSHOT: The following artifacts could not be resolved: com.feilong.platform:feilong-core:jar:1.10.4-SNAPSHOT, com.feilong.platform:feilong-servlet:jar:1.10.4-SNAPSHOT, com.feilong.platform.tools:feilong-tools-velocity:jar:1.10.4-SNAPSHOT, com.feilong.platform.tools:feilong-tools-barcode:jar:1.10.4-SNAPSHOT, com.feilong.platform:feilong-accessor:jar:1.10.4-SNAPSHOT, com.feilong.platform:feilong-core-extension:jar:1.10.4-SNAPSHOT, com.feilong.test:feilong-common-test:jar:1.10.1: Could not find artifact com.feilong.platform:feilong-core:jar:1.10.4-SNAPSHOT in alimaven (http://maven.aliyun.com/nexus/content/groups/public/) -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException
```

此时你需要修改下镜像的 `mirrorOf` ,让镜像排除  `feilong-platform-repository` 仓库

```xml
<mirror>
	<mirrorOf>*,!feilong-platform-repository</mirrorOf>
	<id>alimaven</id>
	<name>aliyun maven</name>
	<url>http://maven.aliyun.com/nexus/content/groups/public/</url>
</mirror>
```

更多关于  maven `mirrorOf`,可以参考 http://maven.apache.org/guides/mini/guide-mirror-settings.html

## 5.帮助

如果仍旧有问题,您可以

:cyclone: feilong 即时交流

|QQ 群 `243306798`
:---------
|![](http://i.imgur.com/cIfglCa.png)

--完
