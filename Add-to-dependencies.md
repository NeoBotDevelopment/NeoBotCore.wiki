NeoBotCoreはJitpackからMavenリポジトリとして開発者向けに提供されています。  
MavenやGradleを用いて依存関係にNeoBotCoreを追加することができます。  

**Gradle**
```gradle
repositories {
	maven { url 'https://m2.dv8tion.net/releases' }
	maven { url 'https://jitpack.io' }
}

dependencies {
        compileOnly 'com.github.NeoBotDevelopment:NeoBotCore:VERSION'
}
```

**Maven**
```xml
<repositories>
        <repository>
            <id>dv8tion</id>
            <name>m2-dv8tion</name>
            <url>https://m2.dv8tion.net/releases</url>
        </repository>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>

<dependencies>
	<dependency>
	    <groupId>com.github.NeoBotDevelopment</groupId>
	    <artifactId>NeoBotCore</artifactId>
	    <version>VERSION</version>
	</dependency>
</dependencies>
```