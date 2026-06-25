1.题目信息
题号：1068 产品销售分析I
链接：https://leetcode.cn/problems/product-sales-analysis-i/description/?envType=study-plan-v2&envId=sql-free-50
难度判断：简单

2.解题思路
两表 右连接

3.代码实现
SELECT product_name, year, price
FROM Product 
RIGHT JOIN Sales 
ON Product.product_id = Sales.product_id;

4.复杂度分析
时间 O(n+m) 空间 O(m)
左表Product行数n，右表Sales行数m

5.踩坑记录
FROM后面跟右表，RIGHT JOIN后面接左表，ON后面是具体连接条件。