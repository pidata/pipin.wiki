# 通过Maven方式引入

```xml
        <dependency>
            <groupId>com.github.pidata</groupId>
            <artifactId>pipin-web</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.github.pidata</groupId>
            <artifactId>pipin-scheduler</artifactId>
            <version>${project.version}</version>
        </dependency>
```

# 以推的方式收取数据

启动PipinServer后，可以通过对应项目的endpoint接口推送上传数据

URL： http://localhost:8080/projects/[projectId]/endpoints
支持CSV（使用参数csv）和Json（使用参数json）方式上传文件

## 关于Converter

Converter是用来做格式转换的类，可以实现io.pipin.core.ext.Converter后，设置在项目里。

```java
public class AsIsConverter implements Converter {
    private String entity;
    private String[] fields;

    public AsIsConverter(String entity, String[] fields) {
        this.entity = entity;
        this.fields = fields;
    }


    public Map<String, Map<String, Object>> convert(Map<String, Object> doc) {
        Map<String, Map<String, Object>> result = new HashMap<String, Map<String, Object>>();
        result.put(entity, doc);
        return result;
    }
}
```

默认的Converter为FlatAndFilterConverter, FlatAndFilterConverter会把输入的JSON格式的树状数据转换成适合关系型数据库存储的格式，并过滤掉不需要的字段。


## 关于去重和Identifier
PiPin通过为指定的字段计算HASH的方式来去重。在项目的MergeSettings设置中需要为entity指定HASH计算的字段名数组。 

```json
{
   "mergeSettings":{"keyMap":{
        "[entityName]":["_id"]
       }
   }
}
```

## 关于EntitySink

EntitySink用于将最终结果写入目标数据库，默认的实现是MongoEntitySink

MongoEntitySink会以entity名做为collection的名字，写入Mongo DB中。

# 以拉的方式收取数据

如果在项目中设置pollSettings，会定期拉取外部数据。

```json
{
  "pollSettings": {
    "startUri": "https://www.teambitionapis.com/tbs/core/v2/tasks:query",
    "pageParameter": "page",
    "pageStartFrom": 1,
    "method": "POST",
    "importer": "",
    "traversalClass": "io.pipin.example.CustomPageableTraversal",
    "extraParams": {
      "tenantId": "111",
      "projectId": "222"
    }
  }
}

```


## 关于Traversal

## 关于JobTrigger


