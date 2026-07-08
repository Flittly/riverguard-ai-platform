# RiverGuard AI Platform v1.0 — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the initial three-repository project skeleton for RiverGuard AI Platform, implementing three-tier RBAC user management (SUPER_ADMIN / ADMIN / USER) as the first functional module.

**Architecture:** Multi-module Maven monolith (`riverguard-ai-server`) with `common` → `module-system` → `server` dependency chain, plus a separate React 19 frontend (`riverguard-ai-web`). Unified `R<T>` response envelope with `@PreAuthorize` annotation-based authorization. JWT token authentication with configurable `sys_role_scope` permission matrix.

**Tech Stack:** Java 21, Spring Boot 4.0.7, Spring Security, MyBatis-Plus 3.5.17 (boot4-starter), PostgreSQL, React 19, Ant Design 5, Zustand, React Router 7, Vite, Glassmorphism CSS.

---

## File Structure Map

### Backend (riverguard-ai-server)
```
pom.xml                                                              # Parent POM
riverguard-common/pom.xml                                            # Common module POM
riverguard-common/src/main/java/io/riverguard/common/
  result/R.java                                                      # Unified response
  exception/BusinessException.java                                   # Business exception
  exception/ResultCode.java                                          # Error code enum
  exception/GlobalExceptionHandler.java                              # @RestControllerAdvice
  entity/BaseEntity.java                                             # @TableId + @TableLogic
riverguard-module-system/pom.xml                                     # System module POM
riverguard-module-system/src/main/java/io/riverguard/module/system/
  entity/SysUser.java, SysRole.java, SysUserRole.java, SysRoleScope.java
  dto/LoginDTO.java, UserCreateDTO.java, UserUpdateDTO.java
  dto/UserPageQuery.java, AssignRoleDTO.java
  vo/LoginVO.java, UserVO.java, RoleVO.java
  mapper/SysUserMapper.java, SysRoleMapper.java
  mapper/SysUserRoleMapper.java, SysRoleScopeMapper.java
  service/UserService.java
  service/impl/UserServiceImpl.java
  controller/AuthController.java, UserController.java, RoleController.java
  config/SecurityConfig.java, JwtProperties.java
  security/JwtTokenProvider.java, JwtAuthFilter.java
  security/UserDetailsServiceImpl.java, CustomUserDetails.java
riverguard-server/pom.xml                                            # Server module POM
riverguard-server/src/main/java/io/riverguard/
  RiverGuardApplication.java
riverguard-server/src/main/resources/
  application.yml, application-dev.yml
docs/sql/V1__init.sql                                                # DDL
```

### Frontend (riverguard-ai-web)
```
package.json, vite.config.ts, tsconfig.json, tsconfig.node.json, index.html
src/
  main.tsx, App.tsx
  api/request.ts
  api/system/auth.ts, user.ts, role.ts
  types/common.ts
  types/system/user.ts, role.ts
  stores/authStore.ts
  router/index.tsx
  components/auth/AuthGuard.tsx
  layouts/main-layout/index.tsx, MainLayout.module.css
  views/login/index.tsx, Login.module.css
  views/home/index.tsx
  views/system/user/index.tsx, User.module.css
  views/profile/index.tsx
  assets/styles/global.css
```

---

### Task 1: Parent POM and Module POMs

**Files:**
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\pom.xml`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\pom.xml`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\pom.xml`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-server\pom.xml`

- [ ] **Step 1: Create parent POM**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\pom.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.0.7</version>
        <relativePath/>
    </parent>

    <groupId>io.riverguard</groupId>
    <artifactId>riverguard-ai-server</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>
    <name>RiverGuard AI Server</name>
    <description>长江崩岸监测预警智能体 - 后端服务</description>

    <modules>
        <module>riverguard-common</module>
        <module>riverguard-module-system</module>
        <module>riverguard-server</module>
    </modules>

    <properties>
        <java.version>21</java.version>
        <mybatis-plus.version>3.5.17</mybatis-plus.version>
        <jjwt.version>0.12.6</jjwt.version>
        <mapstruct.version>1.6.3</mapstruct.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.baomidou</groupId>
                <artifactId>mybatis-plus-bom</artifactId>
                <version>${mybatis-plus.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-api</artifactId>
                <version>${jjwt.version}</version>
            </dependency>
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-impl</artifactId>
                <version>${jjwt.version}</version>
                <scope>runtime</scope>
            </dependency>
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-jackson</artifactId>
                <version>${jjwt.version}</version>
                <scope>runtime</scope>
            </dependency>
            <dependency>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct</artifactId>
                <version>${mapstruct.version}</version>
            </dependency>
            <dependency>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>${mapstruct.version}</version>
                <scope>provided</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <configuration>
                        <source>${java.version}</source>
                        <target>${java.version}</target>
                        <annotationProcessorPaths>
                            <path>
                                <groupId>org.projectlombok</groupId>
                                <artifactId>lombok</artifactId>
                            </path>
                            <path>
                                <groupId>org.mapstruct</groupId>
                                <artifactId>mapstruct-processor</artifactId>
                                <version>${mapstruct.version}</version>
                            </path>
                        </annotationProcessorPaths>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

- [ ] **Step 2: Create riverguard-common POM**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\pom.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>io.riverguard</groupId>
        <artifactId>riverguard-ai-server</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>riverguard-common</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
</project>
```

- [ ] **Step 3: Create riverguard-module-system POM**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\pom.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>io.riverguard</groupId>
        <artifactId>riverguard-ai-server</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>riverguard-module-system</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <dependency>
            <groupId>io.riverguard</groupId>
            <artifactId>riverguard-common</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-impl</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-jackson</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
        </dependency>
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct-processor</artifactId>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>
```

- [ ] **Step 4: Create riverguard-server POM**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-server\pom.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>io.riverguard</groupId>
        <artifactId>riverguard-ai-server</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>riverguard-server</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <dependency>
            <groupId>io.riverguard</groupId>
            <artifactId>riverguard-module-system</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

- [ ] **Step 5: Verify Maven compiles**

Run: `mvn compile -f E:\Graduate\graduate-2\workspace\riverguard-ai-server\pom.xml`
Expected: BUILD SUCCESS (will warn about no source files yet, that's fine)

---

### Task 2: Common Module — Base Classes

**Files:**
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\result\R.java`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\exception\ResultCode.java`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\exception\BusinessException.java`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\exception\GlobalExceptionHandler.java`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\entity\BaseEntity.java`

- [ ] **Step 1: Create result directory and R.java**

```bash
New-Item -ItemType Directory -Path "E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\result" -Force
```

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\result\R.java`
```java
package io.riverguard.common.result;

import lombok.Data;

@Data
public class R<T> {

    private int code;
    private String message;
    private T data;

    private R(int code, String message, T data) {
        this.code = code;
        this.message = message;
        this.data = data;
    }

    public static <T> R<T> ok(T data) {
        return new R<>(200, "success", data);
    }

    public static <T> R<T> ok() {
        return ok(null);
    }

    public static <T> R<T> fail(int code, String message) {
        return new R<>(code, message, null);
    }
}
```

- [ ] **Step 2: Create ResultCode enum**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\exception\ResultCode.java`
```java
package io.riverguard.common.exception;

import lombok.Getter;

@Getter
public enum ResultCode {

    SUCCESS(200, "操作成功"),

    BAD_REQUEST(400, "请求参数错误"),
    UNAUTHORIZED(401, "未登录或 token 已过期"),
    FORBIDDEN(403, "无权限"),
    NOT_FOUND(404, "资源不存在"),

    USERNAME_EXISTS(1001, "用户名已存在"),
    USER_NOT_FOUND(1002, "用户不存在"),
    USER_DISABLED(1003, "用户已被禁用"),
    BAD_CREDENTIALS(1004, "用户名或密码错误"),
    ROLE_NOT_IN_SCOPE(1005, "无权限操作该角色"),

    INTERNAL_ERROR(500, "服务器内部错误");

    private final int code;
    private final String message;

    ResultCode(int code, String message) {
        this.code = code;
        this.message = message;
    }
}
```

- [ ] **Step 3: Create BusinessException**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\exception\BusinessException.java`
```java
package io.riverguard.common.exception;

import lombok.Getter;

@Getter
public class BusinessException extends RuntimeException {

    private final int code;

    public BusinessException(ResultCode resultCode) {
        super(resultCode.getMessage());
        this.code = resultCode.getCode();
    }

    public BusinessException(int code, String message) {
        super(message);
        this.code = code;
    }
}
```

- [ ] **Step 4: Create GlobalExceptionHandler**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\exception\GlobalExceptionHandler.java`
```java
package io.riverguard.common.exception;

import io.riverguard.common.result.R;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public R<Void> handleBusiness(BusinessException e) {
        log.warn("Business exception: code={}, message={}", e.getCode(), e.getMessage());
        return R.fail(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public R<Void> handleValidation(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
                .map(err -> err.getField() + ": " + err.getDefaultMessage())
                .reduce((a, b) -> a + "; " + b)
                .orElse("参数校验失败");
        log.warn("Validation failed: {}", msg);
        return R.fail(400, msg);
    }

    @ExceptionHandler(Exception.class)
    public R<Void> handleUnknown(Exception e) {
        log.error("Unknown exception", e);
        return R.fail(500, "服务器内部错误");
    }
}
```

- [ ] **Step 5: Create BaseEntity**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-common\src\main\java\io\riverguard\common\entity\BaseEntity.java`
```java
package io.riverguard.common.entity;

import com.baomidou.mybatisplus.annotation.*;
import lombok.Data;

import java.time.LocalDateTime;

@Data
public abstract class BaseEntity {

    @TableId(type = IdType.ASSIGN_ID)
    private Long id;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;

    @TableLogic
    private Boolean deleted;
}
```

- [ ] **Step 6: Verify compile**

Run: `mvn compile -f E:\Graduate\graduate-2\workspace\riverguard-ai-server\pom.xml`
Expected: BUILD SUCCESS

---

### Task 3: DDL — Database Schema

**File:**
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\docs\sql\V1__init.sql`

- [ ] **Step 1: Create SQL file**

```bash
New-Item -ItemType Directory -Path "E:\Graduate\graduate-2\workspace\riverguard-ai-server\docs\sql" -Force
```

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\docs\sql\V1__init.sql`
```sql
CREATE TABLE IF NOT EXISTS sys_user (
    id BIGINT PRIMARY KEY,
    username VARCHAR(64) NOT NULL UNIQUE,
    password VARCHAR(256) NOT NULL,
    nickname VARCHAR(64),
    phone VARCHAR(20),
    email VARCHAR(128),
    status SMALLINT NOT NULL DEFAULT 1,
    create_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted SMALLINT NOT NULL DEFAULT 0
);

COMMENT ON TABLE sys_user IS '用户表';
COMMENT ON COLUMN sys_user.status IS '0=禁用 1=启用';
COMMENT ON COLUMN sys_user.deleted IS '0=未删除 1=已删除';

CREATE TABLE IF NOT EXISTS sys_role (
    id BIGINT PRIMARY KEY,
    code VARCHAR(32) NOT NULL UNIQUE,
    name VARCHAR(64) NOT NULL,
    description VARCHAR(256),
    create_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

COMMENT ON TABLE sys_role IS '角色表';

CREATE TABLE IF NOT EXISTS sys_user_role (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    UNIQUE (user_id, role_id)
);

COMMENT ON TABLE sys_user_role IS '用户角色关联表';

CREATE TABLE IF NOT EXISTS sys_role_scope (
    id BIGINT PRIMARY KEY,
    role_id BIGINT NOT NULL,
    manageable_role_id BIGINT NOT NULL,
    UNIQUE (role_id, manageable_role_id)
);

COMMENT ON TABLE sys_role_scope IS '角色管理范围表';

-- 初始化三条角色
INSERT INTO sys_role (id, code, name, description, create_time)
VALUES (1, 'SUPER_ADMIN', '超级管理员', '系统超级管理员，拥有所有权限', NOW())
ON CONFLICT (code) DO NOTHING;

INSERT INTO sys_role (id, code, name, description, create_time)
VALUES (2, 'ADMIN', '管理员', '普通管理员，可管理普通用户', NOW())
ON CONFLICT (code) DO NOTHING;

INSERT INTO sys_role (id, code, name, description, create_time)
VALUES (3, 'USER', '普通用户', '普通用户权限', NOW())
ON CONFLICT (code) DO NOTHING;

-- 初始化角色管理范围
INSERT INTO sys_role_scope (id, role_id, manageable_role_id) VALUES (1, 1, 1) ON CONFLICT DO NOTHING;
INSERT INTO sys_role_scope (id, role_id, manageable_role_id) VALUES (2, 1, 2) ON CONFLICT DO NOTHING;
INSERT INTO sys_role_scope (id, role_id, manageable_role_id) VALUES (3, 1, 3) ON CONFLICT DO NOTHING;
INSERT INTO sys_role_scope (id, role_id, manageable_role_id) VALUES (4, 2, 3) ON CONFLICT DO NOTHING;
```

---

### Task 4: Entities

**Files:**
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysUser.java`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysRole.java`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysUserRole.java`
- Create: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysRoleScope.java`

- [ ] **Step 1: Create directory structure**

```bash
New-Item -ItemType Directory -Path "E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity" -Force
```

- [ ] **Step 2: Create SysUser**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysUser.java`
```java
package io.riverguard.module.system.entity;

import com.baomidou.mybatisplus.annotation.TableName;
import io.riverguard.common.entity.BaseEntity;
import lombok.Data;
import lombok.EqualsAndHashCode;

@Data
@EqualsAndHashCode(callSuper = true)
@TableName("sys_user")
public class SysUser extends BaseEntity {

    private String username;
    private String password;
    private String nickname;
    private String phone;
    private String email;
    private Integer status;
}
```

- [ ] **Step 3: Create SysRole**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysRole.java`
```java
package A:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysRole.java

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import com.baomidou.mybatisplus.annotation.TableName;
import lombok.Data;

import java.time.LocalDateTime;

@Data
@TableName("sys_role")
public class SysRole {

    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    private String code;
    private String name;
    private String description;
    private LocalDateTime createTime;
}
```

- [ ] **Step 3: Create SysRole**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysRole.java`
```java
package io.riverguard.module.system.entity;

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import com.baomidou.mybatisplus.annotation.TableName;
import lombok.Data;

import java.time.LocalDateTime;

@Data
@TableName("sys_role")
public class SysRole {

    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    private String code;
    private String name;
    private String description;
    private LocalDateTime createTime;
}
```

- [ ] **Step 4: Create SysUserRole**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysUserRole.java`
```java
package io.riverguard.module.system.entity;

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import com.baomidou.mybatisplus.annotation.TableName;
import lombok.Data;

@Data
@TableName("sys_user_role")
public class SysUserRole {

    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    private Long userId;
    private Long roleId;
}
```

- [ ] **Step 5: Create SysRoleScope**

File: `E:\Graduate\graduate-2\workspace\riverguard-ai-server\riverguard-module-system\src\main\java\io\riverguard\module\system\entity\SysRoleScope.java`
```java
package io.riverguard.module.system.entity;

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import com.baomidou.mybatisplus.annotation.TableName;
import lombok.Data;

@Data
@TableName("sys_role_scope")
public class SysRoleScope {

    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    private Long roleId;
    private Long manageableRoleId;
}
```

```

- [ ] **Step 6: Verify compile**