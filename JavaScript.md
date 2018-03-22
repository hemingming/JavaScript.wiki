# JavaScript 规范建议 语法糖
1、使用{}代替new Object()，使用[]代替new Array()。<br/>
2、避免使用“,”(逗号)操作符，除非在特定的for 语句的控制部分。(不包括那些被用在对象定义、数组定义、var语句、和参数列表中的逗号分隔符。)<br/>
3、在JavaScript中块没有域。只有函数有域。不要使用块，除非在复合语句中。<br/>
4、使用===和!==操作符会相对好点。==和!=操作符会进行类型强制转换。 特别是，不要将==用于与错值比较（false/null/undefined/“”/0/NaN）。<br/>
5、eval是JavaScript中最容易被滥用的方法。避免使用它。eval有别名。不要使用Function构造器。不要给setTimeout或者setInterval传递字符串参数。