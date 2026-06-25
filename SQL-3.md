1.题目信息
题号：595 大的国家
链接：https://leetcode.cn/problems/big-countries/description/?envType=study-plan-v2&envId=sql-free-50
难度标签：简单

2.解题思路
查询满足条件的元组

3.代码实现
SELECT name, population, area
FROM World
WHERE area >= 3000000 OR population >= 25000000;

4.复杂度分析
单表 WHERE 无索引
时间 O(n)  空间 O(k)

5.踩坑记录
数字注意看清楚位数。