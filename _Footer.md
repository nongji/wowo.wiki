参数格式：
1.用户信息接口: content-type:multipart/form-data
name:"data" content:一个json字符串
{
    "location":"",
     "token":"",
     "location_coordinate":"xx.xxxxxx,yy.yyyyyy"，  
     "user_type":""
}
name:id_card_1 content:一个png文件
name:id_card_2 content:一个png文件
name:certificate_1 content:一个png文件
name:certificate_2 content:一个png文件 ps:可能没有，在user_type是公司或者合作社时有

2.农机登记接口: content-type:multipart/form-data
name:"data" content:一个json字符串
{
     "token":"",
     "drive_type":"",
     "driver_name":"",
     "driver_age":"",
     "driver_gender":"",
     "license_type":"",
     "machine_type":"",
     "machine_name":"",
     "machine_power":"",
     "passenger_num":"",
     "wheel_distance":"",
     "check_time":"",
     "pay_type":"",
     "lease_month":"",
     "lease_time":"",
     "work_condition":"",
     "need_type":"",
     "with_item":"",  ps:可能没有 在need_type是with的时候有
     "house_type":"",
}
name:driver_license content:一个png文件
name:machine_license1 content:一个png文件
name:machine_license2 content:一个png文件

3.获取登记的农机信息列表的接口：content-type:application/json
{
    "token":""
}
返回这个用户登记过的所有农机的信息，每个农机的信息包括农机登记接口中json中的除token外的参数外加上传的图片名和这个农机信息对应的id(不是用户id，是农机信息自身的id)

4.获取图片的接口：content-type:application/json
{
     "token":"",
     "filename":""
}
返回一个图片

5.获取单个农机信息的接口:content-type:application/json
{
     "token":"",
     "id":""     ps:农机信息的id
}
返回这个id对应的农机信息 参数和 4 中单个农机信息的参数一样

6.修改单个农机信息的接口:content-type:multipart/form-data
post请求的参数包含2中的所有参数，json里多一个农机信息的id

7.删除某个农机信息的接口:content-type:application/json
{
     "token":"",
     "id":""
}
删除对应id的农机信息

8.上传在某个农机信息下进行评论的接口:content-type:application/json
{
     "token":"",
     "content":"",
     "name":"",
     "time":"",
     "reply_to":"",
}
reply_to是回复某个评论时被回复的评论的id

9.获取某个农机信息下的评论列表的接口:content-type:application/json
{
     "token":"",
     "id":""   ps:农机信息的id
} 
返回这个农机信息下的所有评论，单个评论的参数包括8中除token外所有的参数外加这个评论的id

10.获取某个某个区域下的农机需求信息列表的接口:content-type:application/json
{
     "token":"",
     "location":""   ps:地址
     "location_coordinate":""  ps:地址的经纬度 格式是latitude,longitude
} 
11.返回的单个农机需求的参数为
{
     "id":"",                ps:需求的id
     "publisher_name":"",    ps:发布者name
     "time":"",              ps:发布时间 格式yyyy-mm-dd hh:mm::ss
     "type":"",              ps:农田类型
     "location":"",          
     "price":"",
     "machine_type":"",      ps:所需的农机类型
     "area":"",              ps:农田面积
     "start_time":"",
     "end_time":""
}

另外 登录时返回的信息加个用户名 用户手机号 是否填写过验证信息