# 对话记录

## 日期：2026-06-05

---

### 用户请求
修复HugController中getHugHistory和getHugStats接口仅凭memberId查询而无userId归属校验的IDOR越权漏洞，需在Mapper层SQL添加user_id与member_id联合查询条件确保用户只能访问自己数据。

---

### 修复过程

#### 1. 代码定位
- **Controller层**: [HugController.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/java/com/hugmom/back/controller/HugController.java)
- **Service接口**: [HugService.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/java/com/hugmom/back/service/HugService.java)
- **Service实现**: [HugServiceImpl.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/java/com/hugmom/back/service/impl/HugServiceImpl.java)
- **Mapper接口**: [HugRecordMapper.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/java/com/hugmom/back/mapper/HugRecordMapper.java)
- **Mapper XML**: [HugRecordMapper.xml](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/resources/mapper/HugRecordMapper.xml)

#### 2. 问题分析
原代码中`getHugHistory`和`getHugStats`接口仅凭`memberId`查询数据，没有校验数据归属的`userId`，导致任意用户可以通过修改`memberId`参数访问其他用户的拥抱历史和统计数据，存在IDOR（Insecure Direct Object Reference）越权漏洞。

#### 3. 修改内容

##### Controller层修改 ([HugController.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/java/com/hugmom/back/controller/HugController.java#L47-L66))
- 添加`HttpServletRequest`参数
- 从`request.getAttribute("userId")`获取当前登录用户ID
- 将`userId`传递给Service层

##### Service层修改
- **接口** ([HugService.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/java/com/hugmom/back/service/HugService.java#L23-L28)): 方法签名添加`userId`参数
- **实现** ([HugServiceImpl.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/java/com/hugmom/back/service/impl/HugServiceImpl.java#L91-L99)): 接收并传递`userId`到Mapper层

##### Mapper层修改
- **接口** ([HugRecordMapper.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/java/com/hugmom/back/mapper/HugRecordMapper.java#L26-L31)): 添加`@Param("userId")`参数
- **XML** ([HugRecordMapper.xml](file:///home/jiangyong/ws/bytedance/solo0601/JY-057/JY-057-15/back/src/main/resources/mapper/HugRecordMapper.xml#L33-L50)): SQL查询条件添加`user_id = #{userId} AND member_id = #{memberId}`

#### 4. 验证结果
- Maven编译通过，无错误

---

### 用户后续请求
把对话导出到conversation.md
