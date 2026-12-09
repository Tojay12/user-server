# user-server

基于 **Spring Boot + Spring Security + JWT** 实现的无状态用户认证与 RBAC 权限管理后端服务。

## 核心特性

- **无状态认证**：基于 JWT（AccessToken + RefreshToken）实现登录鉴权与令牌刷新
- **安全与权限控制**：集成 Spring Security，支持自定义认证逻辑与基于角色/权限（RBAC）的访问控制
- **缓存与会话管理**：集成 Redis 管理令牌缓存及在线状态（支持强制下线 / 登录互斥处理）
- **工程化规范**：统一响应封装、全局异常处理、Swagger 接口文档、MyBatis-Plus / 通用 Mapper 支持

## 技术栈

- **框架**：Spring Boot · Spring Security · MyBatis-Plus
- **存储与缓存**：MySQL（Druid 连接池）· Redis
- **认证与文档**：JWT · Swagger2

## 快速启动

1. 初始化数据库：导入 `src/main/resources/sql/MySQL.sql`
2. 配置环境变量或本地配置（数据库地址、Redis 地址、JWT 签名密钥等）：
   - `DB_PASSWORD`：MySQL 密码
   - `JWT_SECRET`：JWT 签名密钥
   - `ENCRYPT_AES_KEY` / `ENCRYPT_JWT_KEY`：加密私钥（Base64）
3. 启动服务：
   ```bash
   mvn spring-boot:run
   ```

## 开源协议

本项目基于 [MIT](LICENSE) 协议开源。
