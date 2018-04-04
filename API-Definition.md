# HTTP
## 相机 /camera
* 添加相机，post请求
  * /addCamera -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | model        | string     ||
    | brand        | string     ||
    | serialNumber | string     ||
    | registerTime | date       ||
    | status       | int       ||
    | roomId       | string     ||
    | status       | int       ||
    | directStreamId| string    ||

* 获取所有相机信息，get请求
  * /getCameras -返回值：所有相机的list，包含所有字段

* 切换相机状态，即开关，put请求
  * /switchCamera -返回值：切换后相机的status字段

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | cameraId        | string     ||
    | status        | int     ||


* 绑定直推流，put请求
  * /bindStream -返回值：

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | cameraId        | string     ||
    | directStreamId        | string     ||

## 学校 /school
* 添加学校，post请求
  * /addSchool -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | name         | string     ||

* 获取所有学校信息，get请求
  * /getSchools -返回值：所有学校的list，包含所有字段

## 校区 /campus
* 添加校区，post请求
  * /addCampus -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | name         | string     ||
    | schoolId     | string     ||

* 获取所有校区信息，get请求
  * /getCampuses -返回值：所有校区的list，包含所有字段

## 教室 /room
* 添加教室，post请求
  * /addRoom -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | name         | string     ||
    | campusId     | string     ||

* 获取所有教室信息，get请求
  * /getRooms -返回值：所有教室的list，包含所有字段

## 直播间 /liveroom
* 添加直播间，post请求
  * /addLiveroom -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | title         | string     ||
    | description     | string     ||
    | teacherName     | string     ||
    | channelId     | string     ||
    | watchingNumber     | string     ||

* 获取所有直播间信息，get请求
  * /getLiveRooms -返回值：所有直播间的list，包含所有字段

* 获取某频道所有直播间信息，get请求
  * /getTargetLiveRooms?channelId= -返回值：该频道所有直播间的list，包含所有字段

## 频道 /channel
* 添加频道，post请求
  * /addChannel -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | category         | string     ||
    | description     | string     ||

* 获取所有频道信息，get请求
  * /getChannels -返回值：所有频道的list，包含所有字段

## 服务器 /server
* 添加硬件服务器，post请求
  * /addServer -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | ip        | string     ||
    | brand        | string     ||
    | registerTime | date       ||
    | description  | string ||
    | storage       | decimal     ||
    | usedStorage   | decimal     ||
    | cores       | int       ||
    | memory      | int    ||
    | roomId       | string     ||

* 获取所有硬件服务器信息，get请求
  * /getServers -返回值：所有服务器的list，包含所有字段

## 根服务器 /rootServer
* 添加根服务器，post请求
  * /addRootServer -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | serverId        | string     ||
    | port        | string     ||

* 获取所有根服务器信息，get请求
  * /getRootServers -返回值：所有根服务器的list，包含所有字段

## 直播服务器 /liveServer
* 添加直播服务器，post请求
  * /addLiveServer -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | serverId        | string     ||
    | port        | string     ||
    | maxStream | int       ||
    | rootServerId  | string ||

* 获取所有直播服务器信息，get请求
  * /getLiveServers -返回值：所有直播服务器的list，包含所有字段

## 直推流 /directStream
* 添加直推流，post请求
  * /addDirectStream -返回值：生成条目的主键id

    | 参数          | 类型       |  含义  |
    | --------     | -----:     | :----: |
    | liveServerId        | string     ||
    | url        | string     ||
    | liveRoomId | string       ||
    | status  | int ||

* 获取所有直推流信息，get请求
  * /getDirectStreams -返回值：所有直推流的list，包含所有字段
