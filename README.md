<p><h1 align="center">94.学生在线考试管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于ssh的学生在线考试管理系统：前端 jsp、jquery，后端 struts、spring、hibernate，角色分为教师、学生；集成试题管理、课程管理、学生管理，资料管理等功能于一体的系统。

### 访问与账号

- 访问地址：http://localhost:8080/
- 学生：limh 1

### 技术实现

- 前端：JSP / jQuery
- 后端：Struts2 + Spring
- 数据访问：Hibernate
- 项目类型：Struts2 Web 应用

### 核心代码模块

- 核心类：BaseAction、CourseAction、LoginAction、ResAction、RoleAction、ScoreAction、StudyAction、SubjectAction、UserAction、AutoDao、BaseDao、BaseDaoImpl
- 页面文件：index.jsp、login.jsp、meta.jsp、s.jsp、taglibs.jsp、examResult.jsp、showAnswer.jsp、studentManage.jsp、studentQueryByClass.jsp、studentQueryByName.jsp

### 主要功能

#### 学生

- 在线考试：考试课程列表查询，开始考试操作，在线考试答题，提交答卷
- 考试成绩：学生在线考试完成后，系统自动评分，提交答卷后即可查询自己本次的考试成绩
- 个人管理：学生基本信息的查看与修改，只能查询本人自己的信息
- 我的学习：我学习的课程列表记录查询

#### 教师

- 管理试题：试题信息的增删改查，试题类型分为选择题和判断题，可附加试题解析内容
- 课程管理：课程信息的增删改查
- 学生管理：学生信息的增删改查，学生成绩管理
- 学习管理：学习资料的增删改查
- 系统管理：用户信息的增删改查，角色信息的增删改查，资源信息的增删改查

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)