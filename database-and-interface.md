数据库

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

   

3. 课程表（课程号，课程名，授课教师，上课时间(周几,1表示周一)，第几节课开始，第几节课结束,本次签到时间，上了几次课）主键是课程号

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

   

学生注册** 

​	请求地址  post   /

​	请求参数:

|   字段   |   说明   | 类型   | 备注            | 是否必填 |
| :------: | :------: | ------ | --------------- | -------- |
|   type   | 请求类别 | String | 固定为sregister | 是       |
|   name   |   姓名   | String |                 | 是       |
|   sex    |   性别   | Number | 0或1            | 是       |
|  school  |   学校   | String |                 | 是       |
|   sid    |   学号   | String |                 | 是       |
|  number  | 电话号码 | String |                 | 是       |
| password |   密码   | String |                 | 是       |

​	返回参数：

| 字段    | 说明         | 类型   | 备注                         | 是否必填 |
| ------- | ------------ | ------ | ---------------------------- | -------- |
| success | 接口状态信息 | String | 成功:"true"    失败：“false” | 是       |
| error   | 错误信息     | String | 失败会返回的信息             | 否       |

#### **学生登录**

​	请求地址   post /

​	请求参数

| 字段     | 说明     | 类型   | 备注         | 是否必填 |
| -------- | -------- | ------ | ------------ | -------- |
| type     | 请求类别 | String | 固定为slogin | 是       |
| number   | 手机号   | String |              | 是       |
| password | 密码     | String |              | 是       |

​	返回参数

| 字段    | 说明         | 类型   | 备注                           | 是否必填 |
| ------- | ------------ | ------ | ------------------------------ | -------- |
| success | 接口状态信息 | String | 成功为:“true”   失败为:"false" | 是       |
| error   | 错误信息     | String | 失败时返回的信息               | 否       |

#### **学生加载课程**

​	请求地址  post /

​	请求参数

| 字段   | 说明     | 类型   | 备注                 | 是否必填 |
| ------ | -------- | ------ | -------------------- | -------- |
| type   | 请求类别 | String | 固定为“sfetchCourse” | 是       |
| number | 手机号   | String |                      | 是       |

​	返回参数

| 字段    | 说明         | 类型   | 备注                           | 是否必填 |
| ------- | ------------ | ------ | ------------------------------ | -------- |
| success | 接口状态信息 | String | 成功为:“true”   失败为:"false" | 是       |
| course  | 课程列表     | Array  | 成功时返回的信息               | 否       |
| error   | 错误信息     | String | 失败时返回的信息               | 否       |

​	course

| 字段    | 说明         | 类型   | 备注                              | 是否必填 |
| ------- | ------------ | ------ | --------------------------------- | -------- |
| name    | 课程名称     | String |                                   | 是       |
| time    | 上课时间     | Number | 周几                              | 是       |
| start   | 开始节数     | Number |                                   | 是       |
| end     | 结束节数     | Number |                                   | 是       |
| ongoing | 是否正在签到 | String | 正在签到“true”  不正在签到"false" | 是       |
| signed  | 已签到否     | String | 已签到"true" 未签到"false"        | 是       |

#### **学生添加课程**

​	请求地址  post /

​	请求参数

| 字段    | 说明     | 类型   | 备注               | 是否必填 |
| ------- | -------- | ------ | ------------------ | -------- |
| type    | 请求类别 | String | 固定为”saddCourse“ | 是       |
| number  | 手机号   | String |                    | 是       |
| course  | 课程名称 | String |                    | 是       |
| teacher | 授课老师 | String |                    | 是       |

​	返回参数

| 字段    | 说明         | 类型   | 备注                           | 是否必填 |
| ------- | ------------ | ------ | ------------------------------ | -------- |
| success | 接口状态参数 | String | 成功为:“true”   失败为:"false" | 是       |
| error   | 错误信息     | String | 错误时返回的信息               | 否       |

#### **学生获取签到信息**

​	请求地址  post /

​	请求参数

| 字段   | 说明     | 类型   | 备注               | 是否必填 |
| ------ | -------- | ------ | ------------------ | -------- |
| type   | 请求类别 | String | 固定为”sfetchSign“ | 是       |
| course | 课程名称 | String |                    | 是       |

​	返回参数

| 字段     | 说明         | 类型   | 备注                           | 是否必填 |
| -------- | ------------ | ------ | ------------------------------ | -------- |
| success  | 接口状态信息 | String | 成功为:“true”   失败为:"false" | 是       |
| position | 签到地点     | String | 成功时返回                     | 否       |
| time     | 签到时间     | String | 成功时返回                     | 否       |
| timeLast | 签到时长     | Number | 成功时返回                     | 否       |
| error    | 错误信息     | String | 失败时返回                     | 否       |

#### **学生签到**

​	请求地址  post /

​	请求参数

| 字段    | 说明     | 类型   | 备注          | 是否必填 |
| ------- | -------- | ------ | ------------- | -------- |
| type    | 请求类别 | String | 固定为“ssign” | 是       |
| snumber | 手机号   | String |               | 是       |
| course  | 课程名称 | String |               | 是       |

​	返回参数

| 字段    | 说明         | 类型   | 备注                           | 是否必填 |
| ------- | ------------ | ------ | ------------------------------ | -------- |
| success | 接口状态信息 | String | 成功为:“true”   失败为:"false" | 是       |
| error   | 错误信息     | String | 失败时返回                     | 否       |

#### **老师登录**

​	请求地址   post /

​	请求参数

| 字段     | 说明     | 类型   | 备注           | 是否必填 |
| -------- | -------- | ------ | -------------- | -------- |
| type     | 请求类别 | String | 固定为“tlogin” | 是       |
| name     | 用户名   | String |                | 是       |
| password | 密码     | String |                | 是       |

​	返回参数

| 字段    | 说明         | 类型   | 备注                           | 是否必填 |
| ------- | ------------ | ------ | ------------------------------ | -------- |
| success | 接口状态信息 | String | 成功为:“true”   失败为:"false" | 是       |
| error   | 错误信息     | String | 失败时返回                     | 否       |

#### **老师加载课程**

​	请求地址  post  /

​	请求参数

| 字段 | 说明     | 类型   | 备注                 | 是否必填 |
| ---- | -------- | ------ | -------------------- | -------- |
| type | 请求类别 | String | 固定为“tfetchCourse” | 是       |
| name | 用户名   | String |                      | 是       |

​	返回参数

| 字段    | 说明         | 类型   | 备注                           | 是否必填 |
| ------- | ------------ | ------ | ------------------------------ | -------- |
| success | 接口状态信息 | String | 成功为:“true”   失败为:"false" | 是       |
| course  | 课程列表     | Array  | 成功时返回                     | 否       |
| error   | 错误信息     | String | 失败时返回                     | 否       |

​	course 

| 字段     | 说明         | 类型   | 备注                              | 是否必填 |
| -------- | ------------ | ------ | --------------------------------- | -------- |
| name     | 课程名称     | String |                                   | 是       |
| time     | 上课时间     | Number | 周几                              | 是       |
| start    | 开始节数     | Number |                                   | 是       |
| end      | 结束节数     | Number |                                   | 是       |
| ongoing  | 是否正在签到 | String | 正在签到"true"  不正在签到"false" | 是       |
| applynum | 新申请人数   | Number |                                   | 是       |

#### **老师加载课程签到记录**

​	请求地址   post  /

​	请求参数  

| 字段   | 说明     | 类型   | 备注               | 是否必填 |
| ------ | -------- | ------ | ------------------ | -------- |
| type   | 请求类别 | String | 固定为“tfetchSign” | 是       |
| course | 课程名称 | String |                    | 是       |
| name   | 用户名   | String |                    | 是       |

​	返回参数

| 字段    | 说明         | 类型   | 备注                           | 是否必填 |
| ------- | ------------ | ------ | ------------------------------ | -------- |
| success | 接口状态信息 | String | 成功为:“true”   失败为:"false" | 是       |
| sign    | 签到信息     | Array  |                                | 否       |
| error   | 错误信息     | String |                                | 否       |

sign

| 字段      | 说明     | 类型   | 备注 | 是否必填 |
| --------- | -------- | ------ | ---- | -------- |
| time      | 时间     | String |      | 是       |
| position  | 地点     | String |      | 是       |
| signed    | 已签到数 | Number |      | 是       |
| notsigned | 未签到数 | Number |      | 是       |
| nth       | 第几次课 | Number |      | 是       |

#### **老师加载课程某一次的签到情况**

​	请求地址  post  /

​	请求参数

| 字段   | 说明     | 类型   | 备注                    | 是否必填 |
| ------ | -------- | ------ | ----------------------- | -------- |
| type   | 请求类别 | String | 固定为“tfetchsignAlone” | 是       |
| name   | 用户名   | String |                         | 是       |
| course | 课程名称 | String |                         | 是       |
| nth    | 第几次课 | Number |                         | 是       |

​	返回参数

| 字段      | 说明           | 类型   | 备注                           | 是否必填 |
| --------- | -------------- | ------ | ------------------------------ | -------- |
| success   | 接口状态信息   | String | 成功为:“true”   失败为:"false" | 是       |
| signed    | 签到学生列表   | Array  | 成功时返回                     | 否       |
| notsigned | 未签到学生列表 | Array  | 成功时返回                     | 否       |
| error     | 错误信息       | String | 失败时返回                     | 否       |

