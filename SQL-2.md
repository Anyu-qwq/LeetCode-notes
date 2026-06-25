1.题目信息
题号：584 寻找用户推荐人
题目链接：https://leetcode.cn/problems/find-customer-referee/description/?envType=study-plan-v2&envId=sql-free-50
难度标签：简单

2.解题思路
查询满足条件的元组

3.代码实现
SELECT name
FROM Customer
WHERE referee_id != 2 OR referee_id IS NULL;

4.复杂度分析
单表 WHERE 无索引
时间 O(n)  空间 O(k)

5.踩坑记录
题目两个条件字面是AND关系，其实是OR关系，要理清楚输出语句的逻辑关系。