1.题目信息
题号：1378 使用唯一标识码替换员工ID
链接：https://leetcode.cn/problems/replace-employee-id-with-the-unique-identifier/description/?envType=study-plan-v2&envId=sql-free-50
难度标签：简单

2.解题思路
两表 左连接

3.代码实现
SELECT unique_id, name
FROM Employees
LEFT JOIN EmployeeUNI using(id);
或者
SELECT unique_id, name
FROM Employees
LEFT JOIN EmployeeUNI 
ON Employees.id = EmployeeUNI.id;

4.复杂度分析
时间 O(n+m) 空间 O(n)
左表Employees行数n，右表EmployeeUNI行数m

5.踩坑记录
FROM后面跟左表，LEFT JOIN后面接右表，ON后面是具体连接条件。