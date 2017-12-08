XPath是XML Path语言，由W3C定义，使用路径表达式（像在URL中使用的一样）来为XML文档的各部分寻址。就像文件管理系统中的文件路径，最基础的XPath语法跟文件管理系统中的文件路径很像。
XPath表达式由XML文档中的元素和其他节点组成的层次结构，每个级别的元素名可能不是唯一的。XPath表达式标识所有匹配的元素集。
相对特定节点（称为表达式的“上下文”）进行计算。XPath表达式计算后会得到节点集、布尔值、数字或字符串类型的对象。
例如，表达式book/author将返回包含在<book>元素中的<author>元素的节点集（如果这种元素已在源 XML 文档中声明的话）。
此外，XPath 表达式还可以包含谓词（筛选表达式，等价于过滤条件）或函数调用。
例如，表达式 book[@type="Fiction"] 引用其 type 属性已设置为 "Fiction" 的 <book> 元素。
NETCONF XPath能力遵循W3C XPath 1.0规范。

XPath 1.0标准             |    含义
----------------------------------------
位置路径（LocationPath）  | 位置路径是一种 XPath 表达式，用于选择相对于上下文节点的一组节点。在语法上，位置路径由一个或多个定位步骤组成，每个步骤通过正斜杠 (/) 分隔。有两种位置路径：绝对位置路径：/locationstep/locationstep/locationstep；相对位置路径：locationstep/locationstep/locationstep。在不缩写的位置路径中，定位步骤采用以下语法：axis::node-test[predicate]，其中轴和谓词是可选项。
轴（Axis）                | 轴用来定义相对于当前节点的节点集，例如当前节点的所有祖先或子孙j节点，XPath定义的13个轴
节点测试（Node-test）     | 节点测试是 XPath 定位步骤唯一必选的部分。有三种常见的节点测试类型：名称测试，使用扩展名称以及该名称与指定轴的关系来标识要选择的节点。节点类型测试，严格根据节点类型选择节点。确定目标的处理指令测试，仅选择与指定类型匹配的处理指令节点。
谓词（Predicates）        | 谓词是一个 XPath 表达式（等价于过滤条件），用于针对某个轴筛选节点集，并生成一个新的节点集。 此筛选过程包括按顺序针对节点集中的每个节点计算该谓词。谓词表达式计算为数值或布尔值。如果谓词计算为数字，XPath 将该数字与上下文节点的上下文位置进行比较。 如果数字和位置相同（即上下文节点处于树中相应的位置），谓词将计算为 true，上下文节点将包含在新的节点集中。 否则，上下文节点将排除在新节点集之外。数字谓词 [x] 等效于布尔谓词 [position()=x]。如果谓词没有计算为数字，XPath 将使用 boolean 函数将结果转换为布尔值。 例如，谓词 [genre='Computer'] 计算为一个节点集。如果上下文节点有一个内容为Computer的子级<genre>元素，此谓词就计算为true，并且该上下文节点被包括在新节点集内。否则，上下文节点将排除在新节点集之外。
核心函数库                | XPath内置的27个核心函数库

W3C XPath 1.0规范中的13个轴：
轴名称              | 结果
-------------------------------------
ancestor            | 选取当前节点的所有先辈（父、祖父等）
ancestor-or-self    | 选取当前节点的所有先辈（父、祖父等）以及当前节点本身
attribute           | 选取当前节点的所有属性
child               | 选取当前节点的所有子元素
descendant          | 选取当前节点的所有后代元素（子、孙等）
descendant-or-self  | 选取当前节点的所有后代元素（子、孙等）以及当前节点本身
following           | 选取文档中当前节点的结束标签之后的所有节点
following-sibling   | 选取当前节点的所有同级节点，如果当前节点是属性节点或命名空间节点，则选取空
namespace           | 选取当前节点的所有命名空间节点
parent              | 选取当前节点的父节点
preceding           | 选取文档中当前节点的开始标签之前的所有节点
preceding-sibling   | 选取当前节点之前的所有同级节点
self                | 选取当前节点

W3C XPath 1.0规范中的27个內建函数：
分类       |   函数名     | 函数原型      | 功能说明
-------------------------------------------------------------
  布尔函数   | booleanboolean boolean(object)  返回数字、字符串或节点集的布尔值   
  数字函数   | ceilingnumber ceiling(number)  返回大于 num 参数的最小整数。   例子：ceiling(3.14)   结果：4
  字符串函数   | concatstring concat(string, string, string*)  返回字符串的拼接。   例子：concat('XPath ','is ','FUN!')   结果：'XPath is FUN!'
  字符串函数   | containsboolean contains(string, string)如果 string1 包含 string2，则  返回 true，否则  返回 false。   例子：contains('XML','XM')   结果：true
  节点集函数   | countnumber count(node-set)  返回节点的数量。
  布尔函数   | false()boolean false()  返回布尔值 false。   例子：false()   结果：false 
  数字函数   | floornumber floor(number)  返回不大于 num 参数的最大整数。   例子：floor(3.14)   结果：3
  节点集函数   | idnode-set id(object)  返回一个元素节点序列，其ID值等于string参数中指定的一个或多个值
  布尔函数   | langboolean lang(string)如果当前节点的语言匹配指定的语言，则  返回 true。   例子：Lang("en") is true for <p xml:lang="en">...</p>   例子：Lang("de") is false for <p xml:lang="en">...</p>
  节点集函数   | lastnumber last()  返回在被处理的节点列表中的项目数目。   例子：//book[last()]   结果：选择最后一个 book 元素
  节点集函数   | local-namestring local-name(node-set)  返回当前节点的名称或指定节点集中的第一个节点 - 不带有命名空间前缀  节点集函数   | namestring name(node-set?)  返回当前节点的名称或指定节点集中的第一个节点
  节点集函数   | namespace-uristring namespace-uri(node-set?)  返回当前节点或指定节点集中第一个节点的命名空间 URI
  字符串函数   | normalize-spacestring normalize-space(string?)删除指定字符串的开头和结尾的空白，并把内部的所有空白序列替换为一个，然后  返回结果。如果没有 string 参数，则处理当前节点。   例子：normalize-space(' The   XML ')   结果：'The XML'
  布尔函数   | notboolean not(boolean)首先通过 boolean() 函数   | 把参数还原为一个布尔值。如果该布尔值为 false，则  返回 true，否则  返回 true。   例子：not(true())   结果：false
  数字函数   | numbernumber number(object)  返回参数的数值。参数可以是布尔值、字符串或节点集。   例子：number('100')   结果：100
  节点集函数   | positionnumber position()  返回当前正在被处理的节点的 index 位置。   例子：//book[position()<=3]   结果：选择前三个 book 元素
  数字函数   | roundnumber round(number)把 num 参数舍入为最接近的整数。   例子：round(3.14)   结果：3
  字符串函数   | starts-withboolean strats-with(string, string)如果 string1 以 string2 开始，则  返回 true，否则  返回 false。   例子：starts-with('XML','X')   结果：true
  字符串函数   | stringstring string(object?)  返回参数的字符串值。参数可以是数字、逻辑值或节点集。   例子：string(314)   结果："314"
  字符串函数   | string-lengthnumber string-length(string ?)  返回指定字符串的长度。如果没有 string 参数，则  返回当前节点的字符串值的长度。   例子：string-length('Beatles')   结果：7
  字符串函数   | substringstring substring(string, number, number?)  返回从 start 位置开始的指定长度的子字符串。第一个字符的下标是 1。如果省略 len 参数，则  返回从位置 start 到字符串末尾的子字符串。   例子：substring('Beatles',1,4)   结果：'Beat'   例子：substring('Beatles',2)   结果：'eatles'
  字符串函数   | substring-afterstring substring-after(string, string)  返回 string2 在 string1 中出现之后的子字符串。   例子：substring-after('12/10','/')   结果：'10'
  字符串函数   | substring-beforestring substring-before(string, string)  返回 string2 在 string1 中出现之前的子字符串。   例子：substring-before('12/10','/')   结果：'12'
  数字函数   | sumnumber sum(node-set)  返回指定节点集中每个节点的数值的总和
  字符串函数   | translatestring translate(string, string,string)把 string1 中的 string2 替换为 string3。   例子：translate('12:30','30','45')   结果：'12:45'   例子：translate('12:30','03','54')   结果：'12:45'   例子：translate('12:30','0123','abcd')   结果：'bc:da'
  布尔函数   | true()boolean true()  返回布尔值 true。   例子：true()   结果：true
  
W3C XPath 1.0规范中的29个运算符和特殊字符：
类别  符号  描述
路径运算  /  子运算符；选择左侧集合的直接子级。 此路径运算符出现在模式开头时，表示应从根节点选择。
路径运算  //  从当前节点开始递归下降，在任意深度搜索指定元素，此路径运算符出现在模式开头时，表示应从根节点递归下降
路径运算.当前上下文
路径运算..当前上下文节点的父级
表达式@属性，属性名的前缀
通配符@*属性通配符，选择所有属性，与名称无关
分隔符:命名空间分隔符；将命名空间前缀与元素名或属性名分隔。
分组运算符( )括号运算符（优先级最高），为运算分组，明确设置优先级筛选运算符[ ]1. 应用筛选模式（即谓词，包括"过滤表达式"和"轴（向前/向后）"）   2. 下标运算符；用于在集合中编制索引运算符+加运算符-减运算符*1. 乘法   2. 通配符；选择所有元素节点与元素名无关。（不包括文本， 注释，指令等节点，如果也要包含这些节点请用node()函数）运算符div浮点除法运算符mod取余比较运算符=等于比较运算符!=不等于比较运算符<小于比较运算符<=小于等于比较运算符>大于比较运算符>=大于等于布尔运算符and与布尔运算符or或集运算符|集运算，两个节点集合的联合，如：//messages/message/to | //messages/message/cc表达式node()匹配任何类型的节点特殊符号NaNNot a Number特殊符号正无穷Infinity特殊符号负无穷-Infinity特殊符号正00特殊符号负00特殊符号$变量引用，引用某个元素