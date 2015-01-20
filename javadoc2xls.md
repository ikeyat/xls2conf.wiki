## 概要
jUnitのテストケースのjavadocをExcelに生成させる機能です。
javadocのアノテーションをセルにマッピングしたり、テストメソッド名を抽出することができます。
カスタムDocletとして実装されているため、javadocコマンドにより実行する必要があります。

## 機能
### 引数
| 引数名 | 種別 | 内容 |
|:-----------|:------------|:-----------|
| -template <path> | 必須 | Excelひな形の場所  |
| -sheetindex <シート番号> | 必須 | ひな形のシート番号（0～）  |
| -reportdir <path> | 必須 | 出力先の場所  |
| -reportfilename <fileName> | 必須 | 出力ファイル名。{0}に連番、{1}にテストクラス名が置換される。  |
| -sorttag @xxx | 任意 | 昇順ソートするタグ（@xxx）を@xxxで指定。  |


### Excel埋め込みマーカ
| Excel埋め込みマーカ | マーカー種別 | 出力内容 |
|:-----------|:------------|:-----------|
| #cell#className | Cell | テストクラス名fqcn  |
| #row#methodName     |  row | @Testが付いているテストメソッド名 |
| #row@xxx     |  row | テストメソッドjavadoc内の@xxxアノテーションの中身 |
| #row#commentText | row | テストメソッドjavadocの非アノテーション部分 |
| #row#staticText#xxx | row | 固定文字（この例ではxxxが出力される） |
| #row#date#YYYY/MM/DD  | row | フォーマットにしたがった現在日付 |

## 利用方法(Maven)
通常のjavadocと切り替える仕組みがないのが課題。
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
                    <encoding>UTF-8</encoding>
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