## 簡易サンプル

## 外部Jarの使用
-classpathオプションではなく、-docletオプションに外部Jarを:区切りで繋げる。

## 引数
Doclet#optionLength()でreturn 0以外を返さないと不正な引数と扱われてしまう。

## Mavenでの使用方法
### Maven Javadoc Plugin
http://d.hatena.ne.jp/tanamon/20090624/1245843895

Maven Javadoc Pluginは容赦なく標準Javadocの引数を渡してくるので、以下の用に実装し引数エラーを回避する。
```java
public static int optionLength(String option) {
    if (option.equals("-reportdir")) return 2;
    if (option.equals("-template")) return 2;
    return HtmlDoclet.optionLength(option);
}
```

※追記
```xml
<useStandardDocletOptions>false</useStandardDocletOptions>
```
にすれば上記は不要。

## 参考元
http://argius.hatenablog.jp/entry/2014/01/07/222423
https://docs.oracle.com/javase/jp/1.5.0/guide/javadoc/doclet/overview.html
http://d.hatena.ne.jp/tanamon/20090402/1238646762
http://muimi.com/j/doclet/
http://sourceforge.jp/projects/t-doclet/