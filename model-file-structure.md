# 前言
本文主要描述决策树模型文件的结构。首先举例，再进行详细说明

# 模型文件举例
![Sample.xdecision](https://oscimg.oschina.net/oscnet/up-f306a3d2ed79b5d15b0d1736bbdd23a9bb6.png)

[Sample.xdecision模型文件](https://github.com/hejiehui/xDecision/blob/master/com.xrosstools.xdecision.sample/src/main/resources/Sample.xdecision)

    <?xml version="1.0" encoding="UTF-8"?>
    <decision_tree>
     <factors>
      <factor id="Age" index="0">
       <value>below 20</value>
       <value>above 20</value>
      </factor>
      。。。
     </factors>
     <paths>
      <path index="1">0:0</path>
      <path index="2">0:1</path>
      <path index="5">0:1|2:0</path>
      <path index="6">0:1|2:1</path>
      <path index="5">0:0|1:2</path>
      <path index="0">0:0|1:0</path>
      <path index="4">0:0|1:1</path>
     </paths>
     <decisions>
      <decision id="decision0" index="0"/>
      <decision id="decision1" index="1"/>
      <decision id="decision2" index="2"/>
      <decision id="decision3" index="3"/>
      <decision id="decision4" index="4"/>
      <decision id="decision5" index="5"/>
      <decision id="decision6" index="6"/>
     </decisions>
    </decision_tree>

# 模型结构
由上面的内容可以看出，模型文件包含factors，decisions和paths等元素

## Factors节点
包含多个factor节点，代表用户定义的所有factor的集合。

### Factor节点
包含两个属性和多个文本值
* Id：名字
* Index：代表唯一的factor索引值
* value：代表factor的某个取值

## decisions节点
包含用户定义的所有decision

### Decision节点
包含两个属性
* Id：名字
* Index：代表唯一的decision索引值

## Paths节点
包含所有可以触达到某个decision的路径的集合

### path节点
代表一个可以到达某个decision的factor的路径。包含一个属性和一个路径值：
* Index：该路径对应的决策index
* 路径值：由|分隔的一系列节点间的链接。每个链接由:分隔的factor的index和factor value的index所组成

举两个例子方便大家理解

#### 样例1

<path index="2">0:1</path>
<path index="2">代表该路径匹配index值为2的decision，既”decision2”
0:1代表第0个factor的第1个值。既factor: Age对应的第一个值above 20
由之前的图可以看出当Age above 20的时候，可以获得decision2

![Sample.xdecision](https://oscimg.oschina.net/oscnet/up-98b7e29814051e01f72998eab7b15b8d2d9.png)

#### 样例2
<path index="4">0:0|1:1</path>
该path可以匹配index为4的decision，既decision4
0:0|1:1代表两个链接：
* 0:0。含义为第0个factor的第0个值，既Age below 20
* 1:1。含义为第1个factor的第一个值，既Rank为level 2

![Sample.xdecision](https://oscimg.oschina.net/oscnet/up-1424d77d6ef57cdac470849b23ecb999307.png)

# 新增模型元素
从install 1.2.0开始，xdecision tree editor的模型文件增加了三个节点。commnets, parser和evaluator。
commnets允许用户为决策树增加注释；另外两个支持用户更好的定制决策树的使用过程。

## 样例
![expression.xdecision](https://oscimg.oschina.net/oscnet/up-44907064e4f39f0e6aff17e411185fdfbce.png)

增加的属性在属性窗口可以进行编辑

![expression.xdecision](https://oscimg.oschina.net/oscnet/up-e903c2d749cd9570bc236e1e3ca7fceb636.png)

[expression.xdecision模型文件](https://github.com/hejiehui/xDecision/blob/master/com.xrosstools.xdecision.sample/src/main/resources/expression.xdecision)

    <?xml version="1.0" encoding="UTF-8"?>
    
    <decision_tree>
     <comments/>
     <parser/>
     <evaluator>com.xrosstools.xdecision.ext.AviatorPathEvaluator</evaluator>
     <factors>
      <factor id="A" index="0">
       <value>&lt; 20</value>
       <value>&gt; 20</value>
      </factor>
      <factor id="B" index="1">
       <value>== true</value>
       <value>== false</value>
      </factor>
      <factor id="C" index="2">
       <value>== 'abc'</value>
       <value>== 'def'</value>
      </factor>
     </factors>
     <paths>
      <path index="1">0:0</path>
      <path index="2">0:1</path>
      <path index="3">0:0|1:0</path>
      <path index="4">0:0|1:1</path>
      <path index="5">0:1|2:0</path>
      <path index="6">0:1|2:1</path>
     </paths>
     <decisions>
      <decision id="decision0" index="0"/>
      <decision id="decision1" index="1"/>
      <decision id="decision2" index="2"/>
      <decision id="decision3" index="3"/>
      <decision id="decision4" index="4"/>
      <decision id="decision5" index="5"/>
      <decision id="decision6" index="6"/>
     </decisions>
    </decision_tree>
    
## comments节点
还允许用户为决策树添加注释（之前的注释的实现有bug）

## parser
用于解析用户自定义的factor或decision。如果没有提供，则缺省实现DefaultParser就是简单的使用对应的字符串。对应接口为：

[XDecisionTreeParser](https://github.com/hejiehui/xDecision/blob/master/com.xrosstools.xdecision/src/com/xrosstools/xdecision/XDecisionTreeParser.java)

    public interface XDecisionTreeParser {
        Object parseFact(String name, String value);
        Object parseDecision(String name);
    }

如果不提供自定义实现，则缺省实现为：

[DefaultParser](https://github.com/hejiehui/xDecision/blob/master/com.xrosstools.xdecision/src/com/xrosstools/xdecision/DefaultParser.java)

## evaluator
允许用户自定义如何对path进行解析。返回值时某个factor的path/value。接口定义：

[PathEvaluator](https://github.com/hejiehui/xDecision/blob/master/com.xrosstools.xdecision/src/com/xrosstools/xdecision/PathEvaluator.java)

    public interface PathEvaluator {
        Object evaluate(Facts facts, String factorName, Object[] paths); 
    }

如果不提供自定义实现，则缺省实现为：

[DefaultEvaluator](https://github.com/hejiehui/xDecision/blob/master/com.xrosstools.xdecision/src/com/xrosstools/xdecision/DefaultEvaluator.java)

### AviatorPathEvaluator
从xdecision 2.0.0开始提供基于AviatorEvaluator的path实现。xdecision本身对其maven依赖的scope为provided。因此如果用户使用该类，请在主项目里自行添加依赖。

[AviatorPathEvaluator](https://github.com/hejiehui/xDecision/blob/master/com.xrosstools.xdecision/src/com/xrosstools/xdecision/ext/AviatorPathEvaluator.java)

该实现主要是为了支持用户对factor下面的路径进行动态解析。具体做法是用factor的名字拼接上路径上的字符串作为表达式来求值。

具体示例可以参考：

[ExpressionTest](https://github.com/hejiehui/xDecision/blob/master/com.xrosstools.xdecision.sample/src/main/java/com/xrosstools/xdecision/sample/ExpressionTest.java)