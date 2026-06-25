1.题目信息
题号：1148 文章浏览I
链接：https://leetcode.cn/problems/article-views-i/description/?envType=study-plan-v2&envId=sql-free-50
难度标签：简单

2.解题思路
查询满足条件的元组

3.代码实现
SELECT DISTINCT author_id as id
FROM Views
WHERE author_id = viewer_id 
ORDER BY id;

4.复杂度分析
时间 O(n+klogk)  空间 O(m)
O(n)全表扫描过滤，DISTINCT 哈希去重O(m)，ORDER BY排序O(klogk)，最高阶取O(n+klogk) 

5.踩坑记录
(1)原来Views表里没有id这个元组，所以要有author_id来进行as;
(2)去重操作DISTINCT
(3)ORDER BY 对指定字段查询结果升序/降序排序
(4)*区别DISTINCT和GROUP BY的去重性能
    DISTINCT是先全表扫描，然后根据用户的查询条件过滤;
    GROUP BY是先根据用户的查询条件过滤，然后再由其结果集操作扫描;
    后者会消耗更少的内存和IO资源。