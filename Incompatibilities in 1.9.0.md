# 从1.8.8升级到 1.9.0 不兼容升级

为了更好的规划项目,`feilong-taglib` 在 `1.9.0` 版本做了相关调整和优化,此次升级需要有一些兼容性调整,深表歉意

## 1.调整如下:

### 1.1 feilong-taglib-common, feilong-taglib-display 原来两个项目合并成一个

### 1.2 maven 依赖修改

原来的写法

```XML

    <dependency>
        <groupId>com.feilong.platform.taglib</groupId>
        <artifactId>feilong-taglib-common</artifactId>
        <version>${version.feilong-platform}</version>
    </dependency>
    <dependency>
        <groupId>com.feilong.platform.taglib</groupId>
        <artifactId>feilong-taglib-display</artifactId>
        <version>${version.feilong-platform}</version>
    </dependency>
```

修改成

```XML
		<!--feilong-taglib -->
		<dependency>
			<groupId>com.feilong.platform</groupId>
			<artifactId>feilong-taglib</artifactId>
			<version>${version.feilong-platform}</version>
		</dependency>

```

`feilong-taglib` 成为和 `feilong-core` 平级的,`feilong platform` 顶级项目


## 2.使用方面

使用和以前一样使用,`标签uri` 以及`使用方式` 没有任何变更

具体使用说明, 可以参见wiki  https://github.com/venusdrogon/feilong-taglib/wiki


## 3. 疑问

在操作的过程中,有任何的疑问,可以使用下面的联系方式

- 金鑫