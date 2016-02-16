## MRUnit
local での開発に使えるlibrary<br>
[参考ページ](http://www.omotenashi-mind.com/index.php?title=MRUnit%E3%82%92%E7%94%A8%E3%81%84%E3%81%9FMapReduce%E3%81%AE%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88)<br>
[参考ページ](https://cwiki.apache.org/confluence/display/MRUNIT/MRUnit+Tutorial)<br>


色々情報があるが、pom.xmlは下記の記述でないとダメだった。
```
<dependency>
<groupId>org.apache.mrunit</groupId>
<artifactId>mrunit</artifactId>
<version>0.9.0-incubating</version>
<classifier>hadoop1</classifier> 
</dependency>
```