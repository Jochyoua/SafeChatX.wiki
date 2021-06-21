You can add the SafeChat repository to your project by using jitpack.

### Follow these steps
Step 1: Add the JitPack repository to your project!
<table>
<tr>
<td><b>MAVEN</b></td>
<td><b>GRADLE</b></td>
</tr>
<tr>
<td>
<pre>
&lt;repository>
    &lt;id>jitpack.io&lt;/id>
    &lt;url>https://jitpack.io&lt;/url>
&lt;/repository>
</pre>
</td>
<td>
<pre>
repositories {
    maven {
        url 'https://jitpack.io'
    }
}
</pre>
</td>
</tr>
</table>

Step 2: add **SafeChatX** as provided dependency

<table>
<tr><td>MAVEN</td><td>GRADLE</td></tr>
<tr>
<td>
<pre>
&lt;dependency>
    &lt;groupId>com.github.Jochyoua&lt;/groupId>
    &lt;artifactId>SafeChatX&lt;/artifactId>
    &lt;version>2.1.7-SNAPSHOT&lt;/version>
&lt;/dependency>
</pre>
</td>
<td>
<pre>
dependencies {
    implementation 'com.github.Jochyoua:SafeChatX:2.1.7-SNAPSHOT'
}
</pre>
</td>
</tr>