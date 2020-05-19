### **业务需求**

​	我们要做一个用于学生课程签到的智能签到系统。

### 用户需求

1. 老师
   1. 能对课程发起签到(确定签到的位置，签到的时间,签到时长)
   2. 能看到本次及以往的签到记录(已签到的学生和未签到的学生)
   3. 可以添加课程，并对该课程的学生名单进行导入
   4. 对申请上课的学生名单进行验证。
2. 学生
   1. 可以看到自己上的课程(包括由老师导入和自己申请)
   2. 可以对正在签到的课程进行签到(对现在的位置进行定位，人脸识别)

### 系统需求

1. #### 面向用户

   1. #### 老师

      1. **登录注册**（注册可以先不要）

         ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/登录注册.PNG)

      2. **签到**

         可以分别看到  **已有的课程列表**，**某一个课程的签到记录**，**发起签到的界面**，以及**签到的详细信息**

         <img src="https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/签到.PNG"/>

           ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/签到信息.PNG)

         

         3. 学生信息管理。包括（**添加单个学生**（可以先不要），**通过某个学生的提交申请**，**删除学生**（可以先不要），**查看上这门课的全部学生列表**）

         ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/课程管理.PNG)

         ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/添加学生.PNG)

         4. 课程管理  包括 **课程的添加**，**学生名单的导入导出**   这部分在web上实现

            ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/添加课程.PNG)

            ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/导入导出.PNG)

   2. #### **学生**

      1. **登录注册** 包括**人脸的录入**

         ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/学生登录注册.PNG)

      2. **课程的添加** **已有的课程的列表**

         ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/学生端添加课程.PNG)

      3. 签到界面  进行**定位**和**人脸识别**

         ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/学生端签到.PNG)

2. **面向开发**

   流程图

   1. 老师

      ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/教师端流程图.PNG)

      2. 学生端

         ![](https://raw.githubusercontent.com/wiki/hashhashu/smartSign/images/学生端流程图.PNG)