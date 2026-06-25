1.题目信息
题号：1581 进店却未进行过交易的顾客
链接：https://leetcode.cn/problems/customer-who-visited-but-did-not-make-any-transactions/description/?envType=study-plan-v2&envId=sql-free-50
难度判断：简单

2.解题思路
(1)理解需求
题目要我们找：
哪些顾客（customer_id）
有多少次（count_no_trans）
他们去购物中心但没做任何交易

(2)识别关键点
关键点是：如何判断一次访问没有交易？
如果访问在 Transactions 表里有记录 → 有交易
如果访问在 Transactions 表里没记录 → 没有交易

(3)确定用什么操作
要找出"在 A 表中有、但在 B 表中没有"的数据，常用的方法是：
方法：LEFT JOIN + IS NULL
FROM Visits
LEFT JOIN Transactions
ON Visits.visit_id = Transactions.visit_id
WHERE transactions.transaction_id IS NULL

3.代码实现
SELECT customer_id, COUNT(*) AS count_no_trans  //COUNT(customer_id) 也可以
FROM Visits
LEFT JOIN Transactions
ON Visits.visit_id = Transactions.visit_id
WHERE transactions.transaction_id IS NULL
GROUP BY Visits.customer_id;


4.复杂度分析
时间 O(nlogn)  空间 O(n)
LEFT JOIN + IS NULL 的复杂度即上

5.踩坑记录
(1)左连接：在A表中有、但在B表中没有的
   右连接：在A表中没有、但在B表中有的
(2)GROUP BY 的通常使用场景(语义里面有 每个 etc.的意思)：
   统计数量 COUNT()
   求和 SUM()
   平均值 AVG()
   最大值 MAX()
   最小值 MIN()