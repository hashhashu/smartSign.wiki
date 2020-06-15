

1. 数据库

   1. 学生表(学号，姓名，性别，手机号，学校，密码,人脸注册次数,人脸注册时间)主键是手机号

      ```mysql
      create table student(
      	sno varchar(48) null,
      	sname varchar(48) null,
      	sex tinyint(1) null,
      	snumber varchar(48) not null,
      	sschool varchar(48) null,
      	spassword varchar(48)  null,
          sfaceregistercount int(3) default 0,
          sfaceregistertime  TIMESTAMP default CURRENT_TIMESTAMP,
      	primary key(snumber)) default charset utf8mb4;
      ```

      

   2. 学生课程表（手机号，课程号）主键(课程号和手机号)

      ```mysql
      create table sc(
          snumber varchar(48) not null,
          cno varchar(48) not null,
          foreign key(snumber) references student(snumber),
          foreign key(cno) references course(cno),
      	primary key(snumber,cno)) default charset utf8mb4;
      ```

      

   3. 课程表（课程号，课程名，授课教师，上课时间(周几 1表示周一)，第几节课开始，第几节课结束,本次签到时间，本次第几次课）主键是课程号

      ```mysql
      create table course(
          cno varchar(48) not null,
          cname varchar(48) not null,
          cteacher varchar(48) not null,
          ctime int(3) unsigned zerofill null,
          cstart int(3) unsigned zerofill null,
          cend int(3) unsigned zerofill null,
          csigntime 	TIMESTAMP null,
          cnth int(3) unsigned zerofill default 0,
          primary key(cno)) default charset utf8mb4;
      ```

      

   4. 课程签到信息表（课程号，第几次课，签到时间，签到时长，签到地点，已签到学生数，未签到学生数）主键是（课程号和第几次课）

      ```mysql
      create table coursesign(
          cno varchar(48) not null,
          cnth int(3) not null,
          csigntime TIMESTAMP null,
          csigntimelast int(3) default 0,
          csignposi varchar(48) null,
          csigned int(3) default 0,
          cnotsigned int(3) default 0,
          foreign key(cno) references course(cno),
          primary key(cno,cnth)) default charset utf8mb4;
      ```

   5. 学生签到信息（课程号，学生手机号，第几次课，签到时间）主键是（课程号，学生手机号，第几次课）

      ```mysql
      create table studentsign(
      	cno varchar(48) not null,
          snumber varchar(48) not null,
          cnth int(3) not null,
          csignetime TIMESTAMP null,
          foreign key(cno) references course(cno),
          foreign key(snumber) references student(snumber),
          primary key(cno,snumber,cnth)) default charset utf8mb4;
      ```

   6. 申请上课信息(课程号，手机号,老师名字，申请状态(0是未查看，1是接受,2是拒绝))主键是（课程号和手机号）

      ```mysql
      create table studentapply(
      	cno varchar(48) not null,
          snumber varchar(48) not null,
          tname varchar(48) null,
          applystate int(3) default 0,
          primary key(cno,snumber)) default charset utf8mb4;
      ```

      

2. 消息格式

   学生注册(类型，姓名，性别，学校，学号，电话号码，密码)

   ```json
   发送
   {
       "type":"sregister",
       "name":"",
       "sex":"",
       "school":"",
       "sid":"",
       "number":"",
       "password":"",
   }
   
   成功(是否成功)
   {
     "success":"true",
   }
   失败（是否成功，错误信息）
   {
       "success":"false",
       "error":""
   }
   ```

   学生登录(类型,手机号，密码)

   ```json
   发送
   {
       "type":"slogin",
       "number":"",
       "password":"",
   }
   成功(是否成功)
   {
       "success":"true"
   }
   失败（是否成功，错误信息）
   {
       "success":"false",
       "error":""
   }
   ```

   学生加载课程（类型，手机号）

   ```json
   发送
   {
       "type":"sfetchCourse",
       "number":""
   }
   成功(是否成功,课程列表（课程名称，上课时间（周几），开始节数，结束节数，是否正在签到，已签到否))
   {
       "success":"true",
       "course":
       [
         {
             "name":"",
             "time":"",
             "start":"",
             "end":"",
             "ongoing":"true or false",
             "signed":"true or false"
         }
       ]
   }
   失败（是否成功，错误信息）
   {
       "success":"false",
       "error":"",
   }
   ```

   学生添加课程(类型，手机号，课程名称，授课老师)

   ```json
   发送
   {
       "type":"saddCourse",
       "number":"",
       "course":"",
       "teacher":"",
   }
   成功
   {
       "success":"true"
   }
   错误(是否成功，错误信息)
   {
       "success":"false",
       "error":""
   }
   ```

   学生获取签到信息(类型，学号,课程名称)

   ```json
   发送
   {
       "type":"sfetchSign",
       "course":"",
   }
   成功（是否成功，签到地点，签到时间，签到时长）?签到时间和签到时长需要重新获取吗
   {
       "success":"true",
       "position":"",
       "time":"",
       "timeLast":""
   }
   失败（是否成功,错误信息）
   {
       "success":"false",
       "error":""
   }
   ```

   学生人脸注册

   学生人脸认证

   学生签到(手机号,课程名称)  进行时间　地点　人脸验证　　－－－>成功后发送信息　？人脸信息需要发送到服务器上吗

   ```json
   发送
   {
       "type":"ssign",
       "snumber":"",
       "course":""
   }
   ```

   

   

   老师登录(用户名，密码)

   ```json
   发送
   {
      "type":"tlogin",
      "name":"",
      "password":""
   }
   成功
   {
       "success":"true"
   }
   失败
   {
       "success":"false",
       "error":""
   }
   ```

   老师加载课程(用户名)

   ```json
   发送
   {
       "type":"tfetchCourse",
       "name":""
   }
   成功(成功否，课程列表(课程名称，上课时间（周几），开始节数，结束节数,是否正在签到,新申请人数))
   {
       "success":"true",
       "course":
       [
         {
             "name":"",
             "time":"",
             "start":"",
             "end":"",
             "ongoing":"",
             "applynum":""
         }
       ]
   }
   失败
   {
       "success":"false",
       "error":""
   }
   ```

   老师加载课程签到记录

   ```json
   发送（类型，课程名称，用户名）
   {
       "type":"tfetchSign",
       "course":"",
       "name":"",
   }
   成功（成功否，签到信息(时间，地点,已签到数，未签到数,第几次课)列表）?补充
   {
       "success":"true",
       "sign":[
       "time":"",
       "position":"",
       "signed":"",
       "notsigned":"",
       "nth":""
           ]
   }
   失败
   {
       "success":"false",
       "error":"",
   }
   ```

   老师　加载课程某一次的记录情况(名字,课程名称,第几次课)

   ```json
   发送(第几次课,课程号)
   {
       "type":"tfetchsignAlone",
       "name":"",
       "course":"",
       "nth":""
   }
   成功(成功否,已签到学生列表,未签到学生列表)
   {
       "success":"true",
       "signed":["",""],
       "notsigned":["",""]
   }
   错误(成功否，错误信息)
   {
       "success":"false",
       "error":""
   }
                
   ```

   老师发起签到  ?地点信息是什么格式

   ```json
   发送（类型，姓名，课程名称,地点，时长）
   {
       "type":"tpushSign",
       "name":"",
       "course":"",
       "position":"",
       "last":"",
   }
   成功
   {
       "success":"true",
   }
   失败
   {
       "success":"false",
       "error":""
   }
   ```

   老师　查看申请学生的名单

   ```json
   发送(类型，姓名)
   {
       "type":"tapplylist",
       "name":""
   }
   成功(成功否，申请信息(申请学生姓名，学号，电话号码,课程名称)列表)
   {
       "success":"true",
       "applyinfo":[
       	"name":"",
       	"sno":"",
       	"number":"",
       	"course":""
       ]
   }
   失败
   {
       "success":"false",
       "error":""
   }
   ```

   老师　验证通过学生名单

   ```json
   发送(类型，姓名,通过名单(学生电话号码，课程名称)列表)
   {
       "type":"tapprovelist",
       "name":"",
       "list":[
       	"number":"",
       	"course":""
       ]
   }
   成功
   {
       "success":"true"
   }
   失败
   {
       "success":"false",
       "error":""
   }
   ```

   老师　拒绝申请的学生名单

   ```json
   发送(类型,姓名,拒绝学生名单(学生电话号码，课程名称)列表)
   {
       "type":"trejectlist",
       "name":"",
       "list":[
       	"number":"",
       	"course":""
       ]
   }
   成功
   {
       "success":"true"
   }
   失败
   {
       "success":"false",
       "error":""
   }
   ```

   web端导入导出
   web端

   导入学生(逐个导入)

   ```json
   发送(类型，手机号，姓名,课程名)
   {
        "type":"addStudentAlone",
        "number":"",
        "name":"",
        "cname":""
    }
    成功
    {
        "success":"true"
    }
    失败
    {
        "success":"false",
        "error":""
    }
    ```

   