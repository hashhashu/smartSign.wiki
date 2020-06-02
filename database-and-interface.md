

1. 数据库

   1. 学生表(学号，姓名，性别，手机号，学校，密码,人脸注册次数,人脸注册时间)主键是手机号

      ```mysql
      create table Student(
      	Sno varchar(48) not null,
      	Sname varchar(48) not null,
      	Sex char(2) null,
      	Snumber char(11) not null,
      	Sschool varchar(48) null,
      	Spassword varchar(48) not null,
          SfacerigsterCount tinyint(3) null,
          Sfacerigstertime  TIMESTAMP null,
      	primary key(Snumber)) default charset utf8mb4;
      ```

      

   2. 学生课程表（手机号，课程号）主键(课程号和手机号)

      ```mysql
      create table SC(
          Snumber char(20) not null,
          Cno varchar(48) not null,
          foreign key(Snumber) references Student(Snumber),
          foreign key(Cno) references Course(Cno),
      	primary key(Snumber,Cno)) default charset utf8mb4;
      ```

      

   3. 课程表（课程号，课程名，授课教师，上课时间，第几节课开始，第几节课结束,本次签到时间，上了几次课）主键是课程号

      ```mysql
      create table Course(
          Cno varchar(48) not null,
          Cname varchar(48) not null,
          Cteacher varchar(48) not null,
          Ctime tinyint(1) unsigned zerofill null,
          Cstart tinyint(1) unsigned zerofill null,
          Cend tinyint(1) unsigned zerofill null,
          CSigntime 	TIMESTAMP null,
          Ccount tinyint(1) unsigned zerofill default 0,
          primary key(Cno)) default charset utf8mb4;
      ```

      

   4. 课程签到信息表（课程号，第几次课，签到时间，签到时长，签到地点，已签到学生数，未签到学生数）主键是（课程号和第几次课）

      ```mysql
      create table CourseSign(
          Cno varchar(48) not null,
          Cnth tinyint(1) not null,
          Csigntime TIMESTAMP null,
          CsigntimeLast tinyint(3) null,
          CsignPosi varchar(48) null,
          CSigned tinyint(1) null,
          CnotSigned tinyint(1) null,
          foreign key(Cno) references Course(Cno),
          primary key(Cno,Cnth)) default charset utf8mb4;
      ```

   5. 学生签到信息（课程号，学生手机号，第几次课，签到时间）主键是（课程号，学生手机号，第几次课）

      ```mysql
      create table StudentSign(
      	Cno varchar(48) not null,
          Snumber varchar(48) not null,
          Cnth tinyint(1) not null,
          Csignetime TIMESTAMP null,
          foreign key(Cno) references Course(Cno),
          foreign key(Snumber) references Student(Snumber),
          primary key(Cno,Snumber,Cnth)) default charset utf8mb4;
      ```

   6. 申请上课信息(课程号，手机号,老师名字，申请状态(0是未查看，1是接受,2是拒绝))主键是（课程号和手机号）

      ```mysql
      create table StudentApply(
      	Cno varchar(48) not null,
          Snumber varchar(48) not null,
          tname varchar(48) null,
          sstate tinyint(1) null,
          primary key(Cno,Snumber)) default charset utf8mb4;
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
   成功(是否成功,课程列表（课程名，上课时间（周几），开始节数，结束节数，签到时间,签到时长))
   {
       "success":"true",
       "course":
       [
         {
             "name":"",
             "time":"",
             "start":"",
             "end":"",
             "signtime":"",
             "SigntimeLast":""
         }
       ]
   }
   失败（是否成功，错误信息）
   {
       "success":"false",
       "error":"",
   }
   ```

   学生添加课程(类型，手机号，课程，授课老师)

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

   学生获取签到信息(类型，课程号)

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

   学生签到(手机号，签到时间,课程号，第几次课)  进行时间　地点　人脸验证　　－－－>成功后发送信息　？人脸信息需要发送到服务器上吗

   ```json
   发送
   {
       "type":"ssign",
       "time":"",
       "course":"",
       "nth":""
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
   成功(成功否，课程列表(课程名，上课时间（周几），开始节数，结束节数))
   {
       "success":"true",
       "course":
       [
         {
             "name":"",
             "time":"",
             "start":"",
             "end":"",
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
   发送（类型，课程号，用户名）
   {
       "type":"tfetchSign",
       "course":"",
       "name":"",
   }
   成功（成功否，(时间，地点,已签到数，未签到数,第几次课)列表）?补充
   {
       "success":"true",
       [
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

   老师　加载课程某一次的记录情况(名字,课程号,第几次课)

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
   发送（类型，姓名，课程号,时间，地点，时长）
   {
       "type":"tpushSign",
       "name":"",
       "time":"",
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
   成功(成功否，(申请学生姓名，学号，电话号码,课程名)列表)
   {
       "success":"true",
       [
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
   发送(类型，姓名,(学生电话号码，课程名)列表)
   {
       "type":"tapprovelist",
       "name":"",
       [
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
   发送(类型,姓名,(学生电话号码，课程名)列表)
   {
       "type":"trejectlist",
       "name":"",
       [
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

   