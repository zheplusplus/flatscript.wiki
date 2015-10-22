# 将语句块作为管道体

如果一个管道表达式的管道分隔符为 `|:` 且于该分隔符之后直接换行, 那么此后的若干缩进相同且缩进多于该表达式所属的行 (详情参见下面语句缩进规则) 的连续多行均视作该管道的 **末节**. 并且, 在这些语句块中出现的函数返回语句将被视作向结果列表中添加元素并进入下一次循环. 如

    [2, 3, 5, 7, 11, 13] |:
        sqr: $ * $
        if sqr % 4 = 3
            $result.push(sqr)

这将被转换成与下面 Javascript 表达式对应等价的表达式

    (function(list) {
        var key, index = 0, result = [];
        for (key in list) {
            (function(index, element, key) {
                var sqr = element * element;
                if (sqr % 4 === 3) {
                    result.push(sqr);
                }
            })(index, list[index], key);
        }
        return result;
    })([2, 3, 5, 7, 11, 13])

而相应地, 行间管道的两种形式如

    list: [2, 3, 5, 7]
    list |: $ * $
    list |? $ % 3 != 0

等价于下面的代码

    list: [2, 3, 5, 7]
    list |:
        $result.push($ * $)
    list |:
        if $ % 3 != 0
            $result.push($)
