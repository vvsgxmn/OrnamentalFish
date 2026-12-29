# 基于SpringBoot+Vue的观赏鱼销售系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向水族爱好者的观赏鱼及配套器材在线销售系统，针对传统电商缺乏水温、酸碱度与习性等水族专业参数展示、活体运输温控打包选择不明确及新手缺乏养护指导与包损理赔规范等痛点，将品种分类导览、专业参数详情、养护百科赋能、活体温控下单与开箱包损售后整合于统一平台，实现线上选购与履约闭环。

系统采用 Spring Boot + Vue 前后端分离架构与 JWT 无状态鉴权，划分普通买家（USER）与系统管理员（ADMIN）双端角色，内置条件库存锁定与取消自动回滚、订单状态流转、温控打包选择及活体包损凭证审核等业务规则，适合作为毕业设计与课程设计参考。

## 主要功能模块

- **统一认证与双端分流**：支持账号密码登录与买家自助注册（自动签发 JWT 令牌），结合后端 AuthInterceptor 与前端路由守卫实现 USER/ADMIN 角色隔离与禁用账号拦截
- **商品目录与多维检索**：首页展示推荐海报并支持点击直达详情，提供金鱼/锦鲤/热带鱼/大型鱼/水草/器材分类筛选、关键词搜索及推荐/销量/价格多维排序与分页
- **商品详情与水族参数**：支持主图与多图画廊浏览，结构化展示水温、酸碱度、体型规格、习性、养护难度与产地，集成库存销量查看、加购、收藏及历史晒单评价浏览
- **养护百科赋能**：支持按新手开缸、水质管理、疾病防治、鱼缸造景与活体过水分类筛选科普文章，点击阅读全文自动累计阅读量
- **购物车与温控结算**：支持勾选结算、数量步进调节与下架/超库存拦截，下单时选择默认或自定义收货地址及充氧保温/加热暖宝宝/冰袋降温/普通器材打包方式
- **订单全周期与库存闭环**：提交订单实时锁定库存，待支付订单支持模拟支付（累加销量）或取消订单（自动释放库存），已发货支持确认收货，已完成支持多图晒单评价
- **活体包损与售后理赔**：买家可对已发货或已完成订单上传开箱凭证并申请活体包损、包装破损等退款（校验不超实付金额），在我的售后实时跟踪审核进度与处理意见
- **个人中心与收藏管理**：支持维护昵称、手机、邮箱与本地头像上传，管理多套收货地址并一键设为默认，支持在我的收藏网格快速回访或取消收藏商品
- **运营看板与商品分类管控**：管理员数据看板聚合待发货、待售后、订单总数、商品与买家数及最近 5 笔订单，内置 4 张 ECharts 实时可视化图表（销售趋势、订单状态占比、热销销量与库存对比、分类分布）；支持商品档案、分类、海报、百科列表缩略图预览与点击放大
- **履约发货与社区运营管控**：支持待发货订单录入物流公司与运单号发货，审核活体售后凭证并执行同意模拟退款或拒绝，维护首页海报、养护百科、回复买家晒单及禁用/启用买家账号

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus 3.5.3.1 + JJWT 0.9.1 + Hutool 5.8.22
- **前端**：Vue 3.5 + Vue Router 4.6 + Element Plus 2.11 + ECharts + Vite 6
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png?v=20261229" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E5%95%86%E5%9F%8E%E9%A6%96%E9%A1%B5.png?v=20261229" alt="商城首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E5%95%86%E5%93%81%E8%AF%A6%E6%83%85.png?v=20261229" alt="商品详情" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E5%85%BB%E6%8A%A4%E7%99%BE%E7%A7%91.png?v=20261229" alt="养护百科" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E6%88%91%E7%9A%84%E8%AE%A2%E5%8D%95.png?v=20261229" alt="我的订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E7%AE%A1%E7%90%86%E5%91%98%E6%95%B0%E6%8D%AE%E7%9C%8B%E6%9D%BF.png?v=20261229" alt="管理员数据看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E5%95%86%E5%93%81%E6%A1%A3%E6%A1%88%E7%AE%A1%E7%90%86.png?v=20261229" alt="商品档案管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E9%94%80%E5%94%AE%E8%AE%A2%E5%8D%95%E7%AE%A1%E7%90%86.png?v=20261229" alt="销售订单管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E8%AE%BA%E6%96%87%E5%9B%BE1.png?v=20261229" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/%E8%AE%BA%E6%96%87%E5%9B%BE2.png?v=20261229" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/ornamentalfish/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png?v=20261229" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
