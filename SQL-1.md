1.题目信息
题号：1757 可回收且低脂的产品
链接：https://leetcode.cn/problems/recyclable-and-low-fat-products/description/?envType=study-plan-v2&envId=sql-free-50
难度：简单

2.解题思路
查询满足条件的元组

3.代码实现
SELECT product_id
FROM Products
WHERE low_fats = 'Y' AND recyclable = 'Y';

4.复杂度分析
单表 WHERE 无索引 
时间 O(n)  空间 O(k)

5.踩坑记录
(1)查询结果的格式，不能少东西也不能多东西。
(2)枚举类型需要用单引号'Y'。