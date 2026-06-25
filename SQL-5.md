1.题目信息
题号：1683 无效的推文
链接：https://leetcode.cn/problems/invalid-tweets/?envType=study-plan-v2&envId=sql-free-50
难度标签：简单

2.解题思路
查询满足条件的元组

3.代码实现
SELECT tweet_id
FROM Tweets
WHERE char_length(content) > 15;

4.复杂度分析
时间 O(n)  空间 O(k)

5.踩坑记录
计算字符长度函数char_length(...)，但不是content.char_length。