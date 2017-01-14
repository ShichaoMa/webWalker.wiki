在配置文件中配置
```
PDB_DEBUG = True
```
可以开启PDB DEBUG模式

- 若函数报错，则程序阻塞
- 输入key,显示报错的字段
- 输入ex，显示异常信息
- 输入sel_meta,显示该字段的配置信息
- 输入raw_data,显示转换函数原生的抽取信息，没有该变量证明没有提供转换函数及xpath, re, css表达式
- 输入value，显示经过转换函数后的值， 若转换函数报错，则value为空
- 对ex设值为None,则异常不抛出，输入continue, 程序继续进行
- 从sel_meta中取出相关函数，可以对其进行调用，来观察异常情况
**抽取函数报错的一个示例**
```
Traceback (most recent call last):
  File "/home/ubuntu/jay-cluster/webWalker/walker/spiders/utils.py", line 306, in get_val
    value = extract(item, response)
  File "/home/ubuntu/jay-cluster/crawling/spiders/item_field.py", line 113, in <lambda>
    "extract": lambda item, response: 1/0#item["parent_asin"] or item["asin"]
ZeroDivisionError: integer division or modulo by zero
> /home/ubuntu/jay-cluster/webWalker/walker/spiders/utils.py(312)get_val()
-> if ex:
(Pdb) key
'product_id'
(Pdb) ex
ZeroDivisionError('integer division or modulo by zero',)
(Pdb) sel_meta
{'extract': <function <lambda> at 0x7f36cd46a0c8>}
(Pdb) raw_data
*** NameError: name 'raw_data' is not defined
(Pdb) value
''
(Pdb) sel_meta["extract"](item, response)
*** ZeroDivisionError: integer division or modulo by zero
(Pdb) ex = None
(Pdb) continue
```
**转换函数报错的一个示例**
```
Traceback (most recent call last):
  File "/home/ubuntu/jay-cluster/webWalker/walker/spiders/utils.py", line 289, in get_val
    value = function(raw_data, item)
  File "/home/ubuntu/jay-cluster/crawling/spiders/item_field.py", line 176, in <lambda>
    "function": lambda x, item: chain_all([safely_json_loads(format_html_string(y)) for y in x]),
  File "/home/ubuntu/jay-cluster/crawling/spiders/custom_utils.py", line 32, in safely_json_loads
    return json.loads(replace_quote(json_str))
  File "/usr/lib/python2.7/json/__init__.py", line 338, in loads
    return _default_decoder.decode(s)
  File "/usr/lib/python2.7/json/decoder.py", line 366, in decode
    obj, end = self.raw_decode(s, idx=_w(s, 0).end())
  File "/usr/lib/python2.7/json/decoder.py", line 382, in raw_decode
    obj, end = self.scan_once(s, idx)
ValueError: Expecting ',' delimiter: line 1 column 28 (char 27)
> /home/ubuntu/jay-cluster/webWalker/walker/spiders/utils.py(295)get_val()
-> if ex:
(Pdb) key
'variations_data'
(Pdb) ex
ValueError("Expecting ',' delimiter: line 1 column 28 (char 27)",)
(Pdb) sel_meta
{'function': <function <lambda> at 0x7f36cd46a398>, 're': ['"dimensionValuesDisplayData"\\s?:\\s?({.*?}),'], 'default': {}, 'debug': True}
(Pdb) value
''
(Pdb) raw_data
[u'{}', u'{"B00AC6V2ZO":["SM/MD (22" Head Circumference)","Asphalt Grey"],"B00GWT40UO":["Small/Medium","Greystone Blue"],"B00GWT4356":["SM/MD (22\\" Head Circumference)","Rage Red"],"B00AC6V3IK":["LG/XL (22 1/4" Head Circumference)","Asphalt Grey"],"B00GWT41XU":["Large/X-Large","Greystone Blue"],"B00GWT3YM4":["SM/MD (22\\" Head Circumference)","Rambutan Pink"],"B00AC6UWSC":["Small/Medium","TNF White"],"B018RX1QM2":["Large/X-Large","TNF Red"],"B00GWT449Q":["LG/XL (22 1/4\\" Head Circumference)","Rage Red"],"B00GWT3ZRS":["LG/XL (22 1/4\\" Head Circumference)","Rambutan Pink"]}']
(Pdb) sel_meta["function"](raw_data, item)
*** ValueError: Expecting ',' delimiter: line 1 column 28 (char 27)
```
通过debug，一次运行可以确定所有字段的转换函数和抽取函数的异常情况。