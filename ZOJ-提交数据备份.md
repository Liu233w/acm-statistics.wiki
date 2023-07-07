ZOJ（pintia）已经关闭了他们的数据接口，导致 OJAnalyzer 无法再获取其题目信息。因此目前数据库中的数据只能截止到2021年。

现在我把它备份在网盘上，以供需要的人来下载。

由于本人不想使用墙内的网盘，本备份将只提供 MEGA 网盘的链接。但欢迎其他人提供墙内网盘的镜像。

链接： https://mega.nz/file/Mitn3ApY#-Hg45CBrkXTEfLGYOcuu_IZpw66qjEnryh3DXmDTLgw

## 格式

### SubmissionId
ZOJ 上的提交编号

### OnlineJudgeId
固定为 1

### UserName
用户名（字符串）

### Status
题目的提交状态，为以下几种

```
Accepted = 1,
PresentationError = 2,
WrongAnswer = 3,
TimeLimitExceed = 4,
MemoryLimitExceed = 5,
OutputLimitExceed = 6,
RuntimeError = 7,
CompileError = 8,
UnknownError = 9,
SubmitError = 10,
```

### ProblemLabel
题目的编号。跟ZOJ上的编号相同

### Time
提交时间