## 概要


## 利用方法

```xml
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-javadoc-plugin</artifactId>
                <configuration>
                    <doclet>com.example.tools.xls2conf.javadoc2xls.Javadoc2XlsDoclet</doclet>
                    <docletArtifact>
                        <groupId>com.example.tools.xls2conf</groupId>
                        <artifactId>javadoc2xls</artifactId>
                        <version>1.0-SNAPSHOT</version>
                    </docletArtifact>
                    <useStandardDocletOptions>false</useStandardDocletOptions>
                    <additionalparam>
                        -template ${project.basedir}/report/template/sheet_01.xls
                        -reportdir ${project.basedir}/report/testlist
                        -reportfilename {0}_TestCase({1}).xls
                        -sorttag @no
                        -sheetindex 0
                    </additionalparam>
                </configuration>
                <executions>
                </executions>
            </plugin>
        </plugins>
    </build>
```

## Tips
* [Docletについて](https://github.com/ikeyat/xls2conf/wiki/Doclet%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)