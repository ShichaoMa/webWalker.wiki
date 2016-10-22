item_xpath中每个spider对应着一个列表排列着要抓取的所有字段及其配置信息，你问我字段列表为什么不用字典而用列表套元组，因为字典不能排序，然而每个字段的抓取顺序，都框架来说很重要，一些深入的特性将在本节讲到，请仔细阅读哦！
举个栗子先
```
```
### 各函数的输入输出要素
- function: # 转换函数 若为没有此字串，则使用默认转换函数（见下一节）
  - param1:选择器选择结果，若使用xpath表达式，则是scrapy.selector.xpath()的返回值
  - param2:结果集合item（其中包含按顺序抽取完毕的字段值）
  - return:有效字段或空
- function_after: # 增发请求特定转换函数
  - 同上
- extract: # 抽取函数
  - param1:结果集合item（其中包含按顺序抽取完毕的字段值）
  - param2:response 响应对象
  - return:有效字段或空
- extract_after: # 增发请求特定抽取函数
  - 同上
- request_url: # 增发请求url生成函数
  - param1:item 结果集合item（其中包含按顺序抽取完毕的字段值）
  - param2:response 响应对象
  - return:增发请求url或空
各函数执行顺序 function, extract, request_url, function[_after], extract[_after],任意函数只要返回了非空值，则执行中止，非空值作为最终值赋给item中的字段
# 公共函数
function转换函数公共函数使用
以下4个公共函数适用于大多数简单情况，直接在function中配置即可
- function_xpath_common # 默认xpath转换函数
- function_re_common # 默认re转换函数
- format_html_xpath_common # 若从网页中抽取一段html，可以使用该函数格式化
- safely_json_re_common # 若从网页中抽取一段json数据，可以使用该函数格式化
