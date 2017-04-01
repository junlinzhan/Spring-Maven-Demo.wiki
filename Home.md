>
> # Markdown学习
>  1. 标题
>  2. 列表
>  3. 代码块
>  4. 超链接
>  5. 引用图片
>  6. 分割线、强调语句、关键字符处理

--- 

> ## 标题：
>
>      #表示 H1
>      ##表示 H2
>      ###表示 H3...cd existing_folder
git init
git remote add origin git@github.com:kanwangzjm/funiture.git
git add .
git commit
git push -u origin master


> ## 列表
> markdown支持无序和有序列表
> > 无序列表使用星号、加号或是减号作为列表标记
>      ‘+’、‘-’、‘*’
>
> >      +   Red
> >      +   Green
> >      +   Blue

> > 有序列表使用数字加英文句号作为表示
>
> >      1. Red
> >      2. Green
> >      3. Blue 
>
> ## 代码块
> 要在 Markdown 中建立代码区块很简单，只要简单地缩进 4 个空格或是 1 个制表符就可以(注意加上层次)
>
> > 这是一个普通段落：
> >
> >      这是一个代码区块。

> ## 超链接
> 超链接标记分两种：行内式和定义式；
> 不管是哪一种，链接文字都是用 [方括号] 来标记
>
> 这是一个行内式链接：[sms.sf-express.com](http://sms.sf-express.com "SMS系统").
> >
> >      [www.baidu.com](http://www.baidu.com "百度")
> 
> 这是一个定义式链接：[sms.sf-express.com][linkBaidu]
>
> >      [id]: http://www.baidu.com "百度"
>
> ## 引用图片
> Markdown引用图片使用英文感叹号"!"加英文中括号"[]"进行标识
> 
> >      ![替代文字](http://10.88.15.170/trac/sfame2/chrome/common/trac_banner.png "标题")
>
> ## 分割线、强调语句、关键字符处理
>
> 分割线 
>
> > 用三个以上的星号、减号、底线来建立一个分隔线
>
> >      ---
> >      ***
> >      ___

> 强调语句
> 
> > 用"*"或"_"作为标识==em，用"**"或"__"作为标识==strong 语句前后都需要使用标识
>
> > *single asterisks*
> > 
> > **double asterisks**
> >
> > _single underscores_
> >
> > __double underscores__

> >      *single asterisks*
> >      **double asterisks**
> >      _single underscores_
> >      __double underscores__
>
> 关键字符处理
>
> 例如 文字中有"111."这种有序列表格式的值，可以使用"/"进行处理
>
> > 不加"/"：示例1. 文本
>
> > 加上"/"：示例1/. 文本
>
> >     示例1/. 文本

[linkBaidu]: http://sms.sf-express.com "SMS系统"