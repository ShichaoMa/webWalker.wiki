# scrapy 简单介绍

scrapy 是一个流行的python web框架，本二次开发框架基于scrapy开发完成，实现通用部分，仅需要少量配置性代码即可完成一个网站的特定抓取工作
scrapy 运行简单分为四个步骤
- 任务分配
任务分配是由scheduler完成的， 主要的工作函数为enqueue_request和next_request，enqueue_request可以将下载和解析过程中返回的抓取任务请求在放回到队列中。本框架中，返回的抓取任务主要分为三种，第一种是下载出错或者解析出错，被要求重试或重定向时将原任务返回给队列；第二种是解析过程中发现符合要求的链接，比如刚开抓取分类链接，分类链接下面包含很多项目链接，那每个项目链接都是一个符合要求的链接；第三种是抓取项目链接中，有需要增发请求来达到抓取效果的链接，也会被返回。next_request会从任务队列返回一个任务请求，用以下载。任务队列采用redis实现，以优先级排序，优先级大者优先进行抓取。
- 下载
scrapy下载使用的twisted异步架构，可以在settings配置并发数量及超时时间，下载前，请求会依次通过下载中间的process_request。用来对请求进行处理，比如增加user-agent等其它请求头，增加代理配置等等，最后会调用callback函数，在本框架中，分类请求为parse函数，子项目请求为parse_item函数。下载结束后，如果下载没有出错，那么响应会依次倒序通过process_response,对响应进行处理，如果下载出错，则会依次倒序通过process_exception，最后调用request errorback函数（settings中需要配置HTTPERROR_ALLOW_ALL=True）。
- 解析
通过回调函数parse和parse_item，我们可以从响应体中获取重要信息。比如本框架通过parse函数获取下一页链接及子项目链接，然后生成新的请求，返回给任务队列；通过parse_item函数抓取我们配置好的字段。比一件商品的标题，品牌，价格，尺寸，图片等等，将这些信息保存到一个自定义的Item类实例（结果集）中，然后返回一个该实例。
- 持久化结果集
scrapy通过pipline来处理结果集。item实例依次通过每个pipline的process_pipline函数，可能通过dict(item)将数据集转换为字典类型，然后将其保存到文件，excel, mysql, mongodb, hbase等数据库中。



# 用于webWalker的通用抓取函数功能如下
## parse函数
用于抓取分类链接中的所有item url 及所有下一页 url，并生成request用于item抓取及下一页抓取
## parse_item函数 
用于抓取item的所有信息，包括标识号，标题，描述，图片，尺码，价格等信息，可以理解为所能获取到的全部信息
### 以上两个函数均提供了公共实现，通常情况下不需要重写，仅需要配置少量参数即可以实现抓取，下面分开介绍每个函数配置项的编写方法
# parse函数主要功能：
  - 在meta中记录seed(分类链接)
  - 获取所有页面单商品url并生成request
  - 在meta中记录该链接是否为翻页链接
  - 设置商品url及翻页url的回调函数
  - 设定商品url及翻页url的优先级
  - 获取翻页url并生成request
### 如要重写parse函数，请务必实现以上功能
## parse函数配置方法：
parse函数通过配置翻页方式和子项目url获取方式，即可以实现自主翻页和自主抓取分类下的项目链接，但不同的网站，翻页策略有所不同，本框架提供了4种翻页策略，可以满足绝大部分网站的使用，如未能奏效，可以重写parse函数来自主实现。项目链接
### 翻页配置方式
使用ide打开constant/page_xpath.py
```
PAGE_XPATH = { # 定义一组映射key(type=str):value(type=list)
    "bluefly": [ # 你的爬虫的名字，一般可以是网站的名字
        '//*[@id="page-content"]//a[@rel="next"]/@href', # 翻页表达式
        ... # 对于翻页策略为xpath直接获取的情况，可以定义多个表达式，所得到的结果为所有xpath结果的总和
    ],
}
```
### 翻页策略
现在web开发中，翻页策略千变万化，很难完全覆盖，目前框架支持4种翻页策略，几乎可以满足90以上网站的使用
#### 使用xpath翻页
使用xpath直接将网页中，下一页的url匹配出来，这种方式最为常见，常见一些比较简单的网站，这种情况一般是分类页响应时html中就已经包含下一页的链接信息，所以实现起来最容易。有些网站xpath可能会经常变来变去，所以这种策略支持同时配置多个xpath,不管变成什么样，总有一款适合你，不用担心会抓取重复，框架已实现了去重功能，demo 如下
```
"bluefly": [ # 你的爬虫的名字，一般可以是网站的名字
        '//*[@id="page-content"]//a[@rel="next"]/@href', # 翻页表达式
        ... # 可以定义多个表达式，所得到的结果为所有xpath结果的总和
    ],
```
#### 通过js渲染后生成翻页链接的网站抓取策略
这种网站其实非常多，而且样式千变万化，所以该策略不是通过在分类页中抽取下一页来实现翻页的，而是通过分类页动态组建下一页的链接，具体策略分为三种。
##### 1 通过在链接后面加参数实现翻页
这种最简单最常见，demo 如下
```
"jomashop": [ # 你的爬虫的名字，一般可以是网站的名字
        r'(.*?)(p=1)(\d+)(.*)', # 翻页表达式
    ],
```
有必要解释一下这个翻页表达式(正则表达式)：
- 第一组匹配url分页参数前面的部分(不需要修改)
- 第二组匹配分页参数的名字+等号+起始页的页序数(这个要改，比如你的网站翻页是通过增加page参数来实现的，那么这里面就是page=,后面的数字代表你当前是第几页，如果下一页是page=2，那么这个数字填1,如果下一页page=3,那么这个数字填2)
- 第三组匹配当前页数(不需要修改)
- 第四组匹配分页参数后来的值(不需要修改)
比如http://www.nike.com/abc，第二页为http://www.nike.com/abc?pn=1，第三页为http://www.nike.com/abc?pn=2。

##### 2 通过在链接后面加起始项目序号来实现翻页
这种比较奇葩，但也有不少， demo如下
```
"hushpuppies": [
        'start',
    ],
```
配置很简单，start的意思是指标记item开始的那个参数，比如有些网站，第一页没有start，第二页变成了start=30，第三页变成了start=60,以此类推你只要把这个参数名称配置上，就可以了。比如http://www.ecco.com/abc，第二页为http://www.ecco.com/abc?start=30，第三页为http://www.ecco.com/abc?start=60。

##### 3 将页数直接嵌入url中来实现翻页
demo如下
```
'timberland': [
        r'subpath=(/page/)(\d+)(/)',
```
- 其中subpath=用来标明该url是用urlpath中某一部分自增来进行翻页
- 等号后面为正则表达式
    - 第一组用来匹配自增数字前面可能存在的部分（可为空）
    - 第二组用来匹配自增数字
    - 第三组来匹配自增数字后面可能存在的部分（可为空）
比如 http://www.timberland.com.hk/en/men-apparel-shirts，他的第二页变成了http://www.timberland.com.hk/en/men-apparel-shirts/page/2/，那么其中第一组就是/page/， 第二组是2, 第三组是/。
### 项目链接配置方式
打开constant/item_xpath.py
```
ITEM_XPATH ={ # 定义一组映射key(type=str):value(type=list)
    "amazon":[ # 你的爬虫的名字，一般可以是网站的名字
        '//div[@id="resultsCol"]//div[@class="a-row a-spacing-none"]/a[@class="a-link-normal a-text-normal"]/@href', # 链接xpath表达式，可以定义多个，所得到的结果为所有xpath结果的总和，和翻页xpath一样为了防止网站变来变去
        '//div[@id="mainResults"]/ul/li//a[@class="a-link-normal s-access-detail-page  a-text-normal"]/@href',
        '//div[@id="resultsCol"]//div[@class="a-row a-spacing-top-mini"]/a[@class="a-link-normal s-access-detail-page  a-text-normal"]/@href',
    ],
```
一般来说，网站每个项目的链接大都在服务端就将Html渲染完毕，几乎没有通过前端js渲染，我写过几百个网站，就遇到了一个这种前端js渲染，如果真遇到了这种情况，目前框架无能无力，只能在子类中重写parse函数，但请务必实现上述6点功能，不然会出现各种问题。

# parse_item函数主要功能介绍
- 1 构造 item，为item赋初始化值
- 2 为item增加配置的字段
- 3 为特定网站去重复item
- 4 记录抓取的数量
- 5 增发请求抓取特定字段
可以选择重写parse_item函数，但请务必实现（1）（3）（4）功能，具体实现方式请参见父类设置
## 配置详解：
打开constrant/item_field.py
```
BLUEFLY = [ # 所需获得的详细信息

            ('retail_price', { # 价格字段
                "xpath": [ # 提取方式, 还可以使用re, css表达式，按xpath, re, css顺序逐一提取，三者至少选择一个
                    '//*[@id="product-selection"]//span[@class="mz-price-retail-label"]/../text()', # 表达式
                    .... # 可以配置多个，如果第一个表达式提取为空，会使用下一个表达式提取
                ],
                "function": format_html_xpath_common, # 将提取结果转换成所需要的格式，可无，使用默认转换函数
                "extract": lambda item, response: image_urls_from(safely_json_loads(item["color_images"])), # 抽取函数，若转换函数调用完毕之后返回空，则会调用该函数，并返回结果， 可无
                "default": "$100" # 默认值， 可无
                "request_url": lambda item, response: urljoin(item['response_url'], ''.join(response.xpath('//div[@id="unqualifiedBuyBox"]/div/div[1]/a/@href').extract()).strip()) if item['availability'] == 'other' else None, # 若上述步骤未能得到所需值，则提供url做增发请求操作，用于在下一个页面中获取所需值，下一个页面抽取所需值的选择器及选择表达式可配置到已配置的表达式中，下一个页面使用的转换函数和抽取函数可以使用之前的函数，也可以单独配置，配置的名称为function_after以及extract_after，函数结构保持一致。可无
                "skip": True # 若为True，则这个字段仅存在于抓取函数处理过程中，pipline中会略过这个字段，可无
            }),
        ]


ITEM_FIELD = { # 所有网站的映射放到这里面
    "bluefly": BLUEFLY, # 所需获得的详细信息
}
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

