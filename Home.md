Getting Started with NFSdb
--------------------------

First step is to define Data Model. 

* Download [thrift compiler](http://thrift.apache.org/download). Current version of NFSdb supports Thrift 0.9.1.
* Add thrift dependencies to your Maven project 
```xml
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.thrift.tools</groupId>
                <artifactId>maven-thrift-plugin</artifactId>
                <version>0.1.11</version>
                <configuration>
                    <thriftExecutable>thrift-0.9.1.exe</thriftExecutable>
                </configuration>
                <executions>
                    <execution>
                        <id>thrift-sources</id>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>compile</goal>
                        </goals>
                        <configuration>
                            <outputDirectory>target/generated-sources</outputDirectory>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

    <dependencies>
        <dependency>
            <groupId>org.apache.thrift</groupId>
            <artifactId>libthrift</artifactId>
            <version>0.9.1</version>
        </dependency>
    </dependencies>
```
* Create Thrift model class, for example (quote.thrift):

```thrift
namespace java com.mycompany.project.model

struct Quote {
     1: required i64 timestamp;
     2: required string sym;
     3: required double bid;
     4: required double ask;
     5: required i32 bidSize;
     6: required i32 askSize;
     7: required string mode;
     8: required string ex;
}
```
At this point you can create as many model classes as you need. NFSdb does not support nested object, please make sure your model classes are flat.

* Compile your thrift object to produce Quote.java
* Create nfsdb.xml in resources root. Here is sample file:
```xml
<db>
    <journal class="com.nfsdb.journal.test.model.Quote" defaultPath="quote" timestampColumn="timestamp"
             partitionType="MONTH" recordHint="1000000" openPartitionTTL="180" key="sym">
        <sym name="sym" indexed="true" maxsize="4" hintDistinctCount="15"/>
        <sym name="ex" indexed="true" maxsize="2" hintDistinctCount="30"/>
        <sym name="mode" indexed="true" hintDistinctCount="30"/>
    </journal>
</db>
```
nsfdb.xml helps NFSdb.xml to understand your classes better. Every class that is used with NFSdb has to be mentioned in this file as _journal_. In most cases you will have one nfsdb.xml per project.
* Create journal. Here is Java snippet that does it:
```java
        JournalFactory factory = new JournalFactory("c:/data");
        JournalWriter<Quote> writer = factory.writer(Quote.class);
```
* Add some data:
```java
        writer.append(new Quote().setSym("ABC").setAskSize(1000).setAsk(1.33).setTimestamp(System.currentTimeMillis()));
        writer.append(new Quote().setSym("GOOG").setAskSize(1000).setAsk(10.45).setTimestamp(System.currentTimeMillis()));
        writer.append(new Quote().setSym("EXO").setAskSize(1000).setAsk(7.61).setTimestamp(System.currentTimeMillis()));
        writer.commit();
```
* Check that your data is there:
```java
        for (Quote q : writer) {
            System.out.println(q);
        }
```
* Close writer
```java
        writer.close();
```

You can do more things with NFSdb of course. I'll write more of them up on other pages.

Enjoy,
Vlad