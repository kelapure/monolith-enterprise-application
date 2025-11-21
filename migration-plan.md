# Migration Plan: DAO Pattern → Spring Data JPA

## Executive Summary

This plan outlines the transition from manual DAO implementations to Spring Data JPA repositories, eliminating ~500+ lines of boilerplate code, removing the redundant Repository-DAO double layer, and modernizing the data access layer.

**Current State:**
- 5 manual DAO implementations (3 different technologies: Hibernate, JdbcTemplate, Raw JDBC)
- 4 Repository implementations that just delegate to DAOs (unnecessary layer)
- 0 unit tests for DAOs
- Mix of Hibernate 4 SessionFactory and raw JDBC
- No @Transactional boundaries
- Incomplete implementations (EmployeeDao.retrieveEmployee returns null, UserDao.saveUser throws exception)

**Target State:**
- Spring Data JPA repositories (interface-only, no implementation needed)
- Single data access layer (eliminate Repository wrapper)
- Built-in CRUD operations + custom query methods
- Proper transaction management with @Transactional
- Type-safe query methods
- Automatic testing support

---

## Phase 1: Foundation & Setup (Week 1)

### 1.1 Upgrade Dependencies

**Current versions:**
- Spring: 4.3.18+
- Hibernate: 5.4.24.Final (core), 4.3.10.Final (entitymanager) - **VERSION CONFLICT!**
- Java: 1.7

**Action Items:**

#### Update `pom.xml`:

```xml
<properties>
    <!-- Upgrade Java version (Spring Data JPA requires Java 8+) -->
    <java.version>1.8</java.version>

    <!-- Add Spring Data JPA -->
    <spring-data-jpa.version>2.3.9.RELEASE</spring-data-jpa.version>

    <!-- Unify Hibernate versions -->
    <hibernate.version>5.4.32.Final</hibernate.version>

    <!-- Upgrade connection pool from DriverManagerDataSource -->
    <hikaricp.version>3.4.5</hikaricp.version>
</properties>

<dependencies>
    <!-- Add Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.data</groupId>
        <artifactId>spring-data-jpa</artifactId>
        <version>${spring-data-jpa.version}</version>
    </dependency>

    <!-- Unify Hibernate dependencies -->
    <dependency>
        <groupId>org.hibernate</groupId>
        <artifactId>hibernate-core</artifactId>
        <version>${hibernate.version}</version>
    </dependency>

    <dependency>
        <groupId>org.hibernate</groupId>
        <artifactId>hibernate-entitymanager</artifactId>
        <version>${hibernate.version}</version>
    </dependency>

    <!-- Replace DriverManagerDataSource with HikariCP -->
    <dependency>
        <groupId>com.zaxxer</groupId>
        <artifactId>HikariCP</artifactId>
        <version>${hikaricp.version}</version>
    </dependency>
</dependencies>
```

**Testing:** Run `mvn clean compile` to verify dependencies resolve correctly.

---

### 1.2 Configure Spring Data JPA

#### Update `src/main/resources/META-INF/application-context-db.xml`:

**Replace Hibernate 4 SessionFactory with JPA EntityManagerFactory:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jpa="http://www.springframework.org/schema/data/jpa"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans.xsd
           http://www.springframework.org/schema/data/jpa
           http://www.springframework.org/schema/data/jpa/spring-jpa.xsd
           http://www.springframework.org/schema/tx
           http://www.springframework.org/schema/tx/spring-tx.xsd">

    <!-- Enable Spring Data JPA repositories -->
    <jpa:repositories base-package="com.mycompany.entapp.snowman.domain.repository"
                      entity-manager-factory-ref="entityManagerFactory"
                      transaction-manager-ref="transactionManager"/>

    <!-- Enable annotation-driven transaction management -->
    <tx:annotation-driven transaction-manager="transactionManager"/>

    <!-- JPA EntityManagerFactory (replaces Hibernate SessionFactory) -->
    <bean id="entityManagerFactory"
          class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
        <property name="dataSource" ref="dataSource"/>
        <property name="packagesToScan" value="com.mycompany.entapp.snowman.domain.model"/>
        <property name="jpaVendorAdapter">
            <bean class="org.springframework.orm.jpa.vendor.HibernateJpaVendorAdapter">
                <property name="showSql" value="true"/>
                <property name="generateDdl" value="false"/>
                <property name="databasePlatform" value="${hibernate.dialect}"/>
            </bean>
        </property>
        <property name="jpaProperties">
            <props>
                <prop key="hibernate.hbm2ddl.auto">${hibernate.hbm2ddl.auto}</prop>
                <prop key="hibernate.dialect">${hibernate.dialect}</prop>
                <prop key="hibernate.format_sql">true</prop>
            </props>
        </property>
    </bean>

    <!-- HikariCP DataSource (replaces DriverManagerDataSource) -->
    <bean id="dataSource" class="com.zaxxer.hikari.HikariDataSource" destroy-method="close">
        <property name="driverClassName" value="${jdbc.driverClassName}"/>
        <property name="jdbcUrl" value="${jdbc.url}"/>
        <property name="username" value="${jdbc.username}"/>
        <property name="password" value="${jdbc.password}"/>
        <property name="maximumPoolSize" value="10"/>
        <property name="minimumIdle" value="2"/>
        <property name="connectionTimeout" value="30000"/>
    </bean>

    <!-- JPA Transaction Manager (replaces HibernateTransactionManager) -->
    <bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager">
        <property name="entityManagerFactory" ref="entityManagerFactory"/>
    </bean>

    <!-- Keep JdbcTemplate for backwards compatibility during migration -->
    <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
        <property name="dataSource" ref="dataSource"/>
    </bean>

    <bean id="persistenceExceptionTranslationPostProcessor"
          class="org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor"/>
</beans>
```

**Testing:** Start application and verify it boots without errors.

---

## Phase 2: Create Spring Data JPA Repositories (Week 2)

### 2.1 Strategy Decision: Repository Pattern

**RECOMMENDED APPROACH:** Eliminate the redundant Repository layer entirely.

**Current Architecture (Anti-pattern):**
```
RestEndpoint → Service → Repository → DAO → Database
                            ↓
                    (Just delegates to DAO)
```

**Target Architecture:**
```
RestEndpoint → Service → Spring Data Repository → Database
                              ↓
                    (No implementation needed!)
```

**Benefits:**
- Eliminates ~200 lines of useless delegation code
- Single source of truth for data access
- Follows Spring Data conventions
- Easier to maintain

---

### 2.2 Create Spring Data JPA Repositories

#### Location: `src/main/java/com/mycompany/entapp/snowman/domain/repository/`

#### Example 1: EmployeeRepository

**BEFORE** (src/main/java/.../domain/repository/EmployeeRepository.java):
```java
public interface EmployeeRepository {
    Employee findEmployee(int employeeId);
    void saveEmployee(Employee employee);
    void removeEmployee(int employeeId);
}
```

**AFTER** (Spring Data JPA):
```java
package com.mycompany.entapp.snowman.domain.repository;

import com.mycompany.entapp.snowman.domain.model.Employee;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface EmployeeRepository extends JpaRepository<Employee, Integer> {

    // Spring Data provides automatically:
    // - Optional<Employee> findById(Integer id)
    // - Employee save(Employee entity)
    // - void deleteById(Integer id)
    // - List<Employee> findAll()
    // - long count()
    // - boolean existsById(Integer id)

    // Custom query methods (optional - Spring Data derives query from method name):
    Optional<Employee> findByFirstnameAndSurname(String firstname, String surname);

    List<Employee> findByRole_RoleName(String roleName);

    // For complex queries, use @Query annotation:
    @Query("SELECT e FROM Employee e JOIN FETCH e.projects WHERE e.id = :id")
    Optional<Employee> findByIdWithProjects(@Param("id") Integer id);
}
```

#### Example 2: ProjectRepository

```java
package com.mycompany.entapp.snowman.domain.repository;

import com.mycompany.entapp.snowman.domain.model.Project;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

@Repository
public interface ProjectRepository extends JpaRepository<Project, Integer> {

    // All CRUD operations inherited from JpaRepository

    // Custom query methods:
    List<Project> findByClient_Id(Integer clientId);

    List<Project> findByStartDateBetween(LocalDate startDate, LocalDate endDate);

    @Query("SELECT p FROM Project p LEFT JOIN FETCH p.employees WHERE p.id = :id")
    Optional<Project> findByIdWithEmployees(@Param("id") Integer id);

    long countByClient_Id(Integer clientId);
}
```

#### Example 3: ClientRepository

```java
package com.mycompany.entapp.snowman.domain.repository;

import com.mycompany.entapp.snowman.domain.model.Client;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface ClientRepository extends JpaRepository<Client, Integer> {

    Optional<Client> findByName(String name);

    List<Client> findByNameContainingIgnoreCase(String nameFragment);

    boolean existsByName(String name);
}
```

#### Example 4: UserRepository (currently using JdbcTemplate)

```java
package com.mycompany.entapp.snowman.domain.repository;

import com.mycompany.entapp.snowman.domain.model.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface UserRepository extends JpaRepository<User, Integer> {

    Optional<User> findByUsername(String username);

    Optional<User> findByEmail(String email);

    boolean existsByUsername(String username);
}
```

#### Example 5: ApplicationInfoRepository (currently using Raw JDBC)

```java
package com.mycompany.entapp.snowman.domain.repository;

import com.mycompany.entapp.snowman.domain.model.AppInfo;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface ApplicationInfoRepository extends JpaRepository<AppInfo, Integer> {

    // findAll() inherited from JpaRepository replaces loadApplicationInfos()

    List<AppInfo> findByVersionContaining(String version);
}
```

---

### 2.3 Delete Old Implementation Classes

**Files to DELETE:**
```
src/main/java/com/mycompany/entapp/snowman/
├── domain/repository/impl/
│   ├── EmployeeRepositoryImpl.java          ❌ DELETE
│   ├── ProjectRepositoryImpl.java           ❌ DELETE
│   ├── ClientRepositoryImpl.java            ❌ DELETE
│   └── ApplicationInfoRepositoryImpl.java   ❌ DELETE
│
└── infrastructure/db/dao/
    ├── EmployeeDao.java                     ❌ DELETE
    ├── ProjectDao.java                      ❌ DELETE
    ├── ClientDao.java                       ❌ DELETE
    ├── UserDao.java                         ❌ DELETE
    ├── ApplicationInfoDao.java              ❌ DELETE
    ├── impl/
    │   ├── EmployeeDaoImpl.java            ❌ DELETE
    │   ├── ProjectDaoImpl.java             ❌ DELETE
    │   ├── ClientDaoImpl.java              ❌ DELETE
    │   ├── UserDaoImpl.java                ❌ DELETE
    │   └── ApplicationInfoDaoImpl.java     ❌ DELETE
    ├── AbstractHibernateDao.java           ❌ DELETE
    └── AbstractJDBCDao.java                ❌ DELETE
```

**Total files deleted:** 17 files (~600+ lines of code)

---

## Phase 3: Update Service Layer (Week 3)

### 3.1 Add @Transactional Annotations

Services need explicit transaction boundaries now.

#### Example: EmployeeServiceImpl

**BEFORE:**
```java
@Service
public class EmployeeServiceImpl implements EmployeeService {

    @Autowired
    private EmployeeRepository employeeRepository;

    @Override
    public Employee getEmployee(int employeeId) {
        return employeeRepository.findEmployee(employeeId);
    }

    @Override
    public void createEmployee(Employee employee) {
        employeeRepository.saveEmployee(employee);
    }
}
```

**AFTER:**
```java
package com.mycompany.entapp.snowman.domain.service.impl;

import com.mycompany.entapp.snowman.domain.model.Employee;
import com.mycompany.entapp.snowman.domain.repository.EmployeeRepository;
import com.mycompany.entapp.snowman.domain.service.EmployeeService;
import com.mycompany.entapp.snowman.domain.exception.EmployeeNotFoundException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional(readOnly = true)  // Default: read-only transactions
public class EmployeeServiceImpl implements EmployeeService {

    private final EmployeeRepository employeeRepository;

    // Constructor injection (better than @Autowired field injection)
    public EmployeeServiceImpl(EmployeeRepository employeeRepository) {
        this.employeeRepository = employeeRepository;
    }

    @Override
    public Employee getEmployee(int employeeId) {
        return employeeRepository.findById(employeeId)
                .orElseThrow(() -> new EmployeeNotFoundException(
                    "Employee not found with id: " + employeeId));
    }

    @Override
    @Transactional  // Write transaction (overrides class-level readOnly=true)
    public void createEmployee(Employee employee) {
        employeeRepository.save(employee);
    }

    @Override
    @Transactional
    public void updateEmployee(Employee employee) {
        Employee existing = employeeRepository.findById(employee.getId())
                .orElseThrow(() -> new EmployeeNotFoundException(
                    "There is no existing employee with id: " + employee.getId()));

        // Update fields
        existing.setFirstname(employee.getFirstname());
        existing.setSurname(employee.getSurname());
        existing.setRole(employee.getRole());

        employeeRepository.save(existing);
    }

    @Override
    @Transactional
    public void deleteEmployee(int employeeId) {
        if (!employeeRepository.existsById(employeeId)) {
            throw new EmployeeNotFoundException(
                "There is no existing employee with id: " + employeeId);
        }
        employeeRepository.deleteById(employeeId);
    }
}
```

**Key Changes:**
1. ✅ Constructor injection instead of field injection
2. ✅ `@Transactional(readOnly = true)` at class level
3. ✅ `@Transactional` for write operations
4. ✅ Use `Optional<T>` instead of null checks
5. ✅ Custom exceptions instead of RuntimeException
6. ✅ Spring Data methods: `findById()`, `save()`, `deleteById()`, `existsById()`

---

### 3.2 Create Custom Domain Exceptions

**Create:** `src/main/java/com/mycompany/entapp/snowman/domain/exception/`

```java
// EmployeeNotFoundException.java
package com.mycompany.entapp.snowman.domain.exception;

public class EmployeeNotFoundException extends BusinessException {
    public EmployeeNotFoundException(String message) {
        super(message);
    }
}

// ProjectNotFoundException.java
package com.mycompany.entapp.snowman.domain.exception;

public class ProjectNotFoundException extends BusinessException {
    public ProjectNotFoundException(String message) {
        super(message);
    }
}

// ClientNotFoundException.java
package com.mycompany.entapp.snowman.domain.exception;

public class ClientNotFoundException extends BusinessException {
    public ClientNotFoundException(String message) {
        super(message);
    }
}
```

---

### 3.3 Update All Service Implementations

Apply the same pattern to:
- ✅ `ProjectServiceImpl.java`
- ✅ `ClientServiceImpl.java`
- ✅ `UserServiceImpl.java`
- ✅ `ApplicationInfoServiceImpl.java`

---

## Phase 4: Testing (Week 4)

### 4.1 Create Repository Tests

Spring Data JPA provides excellent testing support.

#### Example: EmployeeRepositoryTest

**Create:** `src/test/java/com/mycompany/entapp/snowman/domain/repository/EmployeeRepositoryTest.java`

```java
package com.mycompany.entapp.snowman.domain.repository;

import com.mycompany.entapp.snowman.domain.model.Employee;
import com.mycompany.entapp.snowman.domain.model.EmployeeRole;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;
import org.springframework.test.context.junit4.SpringRunner;

import java.util.Optional;

import static org.junit.Assert.*;

@RunWith(SpringRunner.class)
@DataJpaTest  // Sets up in-memory database, configures Spring Data JPA
public class EmployeeRepositoryTest {

    @Autowired
    private TestEntityManager entityManager;

    @Autowired
    private EmployeeRepository employeeRepository;

    @Test
    public void whenFindById_thenReturnEmployee() {
        // given
        Employee employee = new Employee();
        employee.setFirstname("John");
        employee.setSurname("Doe");
        entityManager.persist(employee);
        entityManager.flush();

        // when
        Optional<Employee> found = employeeRepository.findById(employee.getId());

        // then
        assertTrue(found.isPresent());
        assertEquals("John", found.get().getFirstname());
        assertEquals("Doe", found.get().getSurname());
    }

    @Test
    public void whenSave_thenPersistEmployee() {
        // given
        Employee employee = new Employee();
        employee.setFirstname("Jane");
        employee.setSurname("Smith");

        // when
        Employee saved = employeeRepository.save(employee);

        // then
        assertNotNull(saved.getId());
        Employee found = entityManager.find(Employee.class, saved.getId());
        assertNotNull(found);
        assertEquals("Jane", found.getFirstname());
    }

    @Test
    public void whenDeleteById_thenRemoveEmployee() {
        // given
        Employee employee = new Employee();
        employee.setFirstname("Bob");
        employee.setSurname("Johnson");
        entityManager.persist(employee);
        entityManager.flush();
        int id = employee.getId();

        // when
        employeeRepository.deleteById(id);

        // then
        Employee found = entityManager.find(Employee.class, id);
        assertNull(found);
    }

    @Test
    public void whenFindByFirstnameAndSurname_thenReturnEmployee() {
        // given
        Employee employee = new Employee();
        employee.setFirstname("Alice");
        employee.setSurname("Williams");
        entityManager.persist(employee);
        entityManager.flush();

        // when
        Optional<Employee> found = employeeRepository
                .findByFirstnameAndSurname("Alice", "Williams");

        // then
        assertTrue(found.isPresent());
        assertEquals(employee.getId(), found.get().getId());
    }
}
```

---

### 4.2 Update Service Tests

**Update:** `src/test/java/com/mycompany/entapp/snowman/domain/service/impl/EmployeeServiceImplUTest.java`

```java
package com.mycompany.entapp.snowman.domain.service.impl;

import com.mycompany.entapp.snowman.domain.EmployeeTestHelper;
import com.mycompany.entapp.snowman.domain.exception.EmployeeNotFoundException;
import com.mycompany.entapp.snowman.domain.model.Employee;
import com.mycompany.entapp.snowman.domain.repository.EmployeeRepository;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.runners.MockitoJUnitRunner;

import java.util.Optional;

import static org.junit.Assert.*;
import static org.mockito.Mockito.*;

@RunWith(MockitoJUnitRunner.class)
public class EmployeeServiceImplUTest {

    private static final int EMPLOYEE_ID = 1;

    @Mock
    private EmployeeRepository employeeRepository;

    @InjectMocks
    private EmployeeServiceImpl service;

    @Test
    public void testGetEmployee_whenExists_thenReturnEmployee() {
        // given
        Employee employee = EmployeeTestHelper.getEmployee();
        when(employeeRepository.findById(EMPLOYEE_ID))
                .thenReturn(Optional.of(employee));

        // when
        Employee result = service.getEmployee(EMPLOYEE_ID);

        // then
        assertNotNull(result);
        assertEquals(employee, result);
        verify(employeeRepository, times(1)).findById(EMPLOYEE_ID);
    }

    @Test(expected = EmployeeNotFoundException.class)
    public void testGetEmployee_whenNotExists_thenThrowException() {
        // given
        when(employeeRepository.findById(EMPLOYEE_ID))
                .thenReturn(Optional.empty());

        // when
        service.getEmployee(EMPLOYEE_ID);

        // then - exception thrown
    }

    @Test
    public void testCreateEmployee() {
        // given
        Employee employee = EmployeeTestHelper.getEmployee();
        when(employeeRepository.save(employee)).thenReturn(employee);

        // when
        service.createEmployee(employee);

        // then
        verify(employeeRepository, times(1)).save(employee);
    }

    @Test
    public void testDeleteEmployee_whenExists_thenDelete() {
        // given
        when(employeeRepository.existsById(EMPLOYEE_ID)).thenReturn(true);
        doNothing().when(employeeRepository).deleteById(EMPLOYEE_ID);

        // when
        service.deleteEmployee(EMPLOYEE_ID);

        // then
        verify(employeeRepository, times(1)).existsById(EMPLOYEE_ID);
        verify(employeeRepository, times(1)).deleteById(EMPLOYEE_ID);
    }

    @Test(expected = EmployeeNotFoundException.class)
    public void testDeleteEmployee_whenNotExists_thenThrowException() {
        // given
        when(employeeRepository.existsById(EMPLOYEE_ID)).thenReturn(false);

        // when
        service.deleteEmployee(EMPLOYEE_ID);

        // then - exception thrown
    }
}
```

---

### 4.3 Integration Tests

**Create:** `src/test/java/com/mycompany/entapp/snowman/domain/service/impl/EmployeeServiceIntegrationTest.java`

```java
package com.mycompany.entapp.snowman.domain.service.impl;

import com.mycompany.entapp.snowman.domain.exception.EmployeeNotFoundException;
import com.mycompany.entapp.snowman.domain.model.Employee;
import com.mycompany.entapp.snowman.domain.service.EmployeeService;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.transaction.annotation.Transactional;

import static org.junit.Assert.*;

@RunWith(SpringRunner.class)
@SpringBootTest
@Transactional  // Rollback after each test
public class EmployeeServiceIntegrationTest {

    @Autowired
    private EmployeeService employeeService;

    @Test
    public void testCreateAndRetrieveEmployee() {
        // given
        Employee employee = new Employee();
        employee.setFirstname("Integration");
        employee.setSurname("Test");

        // when
        employeeService.createEmployee(employee);
        Employee retrieved = employeeService.getEmployee(employee.getId());

        // then
        assertNotNull(retrieved);
        assertEquals("Integration", retrieved.getFirstname());
        assertEquals("Test", retrieved.getSurname());
    }

    @Test(expected = EmployeeNotFoundException.class)
    public void testGetNonExistentEmployee() {
        employeeService.getEmployee(99999);
    }
}
```

---

## Phase 5: Cleanup & Validation (Week 5)

### 5.1 Delete Old Repository Implementation Tests

**Files to DELETE:**
```
src/test/java/com/mycompany/entapp/snowman/domain/repository/impl/
├── EmployeeRepositoryImplUTest.java         ❌ DELETE
├── ProjectRepositoryImplUTest.java          ❌ DELETE
└── ApplicationInfoRepositoryImplUTest.java  ❌ DELETE
```

These tests just verified delegation to DAOs (no longer needed).

---

### 5.2 Remove Unused Dependencies

Update `pom.xml` to remove:
```xml
<!-- REMOVE if not used elsewhere -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-jdbc</artifactId>  <!-- if UserDao was the only usage -->
</dependency>
```

---

### 5.3 Validation Checklist

- [ ] All services use Spring Data repositories
- [ ] All services have @Transactional annotations
- [ ] All DAOs and DAO implementations deleted
- [ ] All Repository implementations deleted
- [ ] Constructor injection used instead of field injection
- [ ] Custom exceptions instead of RuntimeException
- [ ] Optional<T> used for nullable returns
- [ ] Unit tests pass (`mvn test`)
- [ ] Integration tests pass
- [ ] Application starts without errors (`java -jar target/Snowman.jar`)
- [ ] REST endpoints work correctly
- [ ] Database queries execute correctly (check logs for SQL)
- [ ] Transactions commit/rollback correctly

---

## Phase 6: Advanced Features (Optional - Week 6+)

### 6.1 Add Query Method Extensions

For complex queries, use `@Query`:

```java
@Repository
public interface ProjectRepository extends JpaRepository<Project, Integer> {

    @Query("SELECT p FROM Project p WHERE p.startDate >= :startDate " +
           "AND p.client.id = :clientId ORDER BY p.startDate DESC")
    List<Project> findRecentProjectsByClient(
        @Param("startDate") LocalDate startDate,
        @Param("clientId") Integer clientId
    );

    @Query(value = "SELECT * FROM project WHERE YEAR(start_date) = :year",
           nativeQuery = true)
    List<Project> findProjectsByYear(@Param("year") int year);
}
```

---

### 6.2 Add Pagination Support

```java
@Repository
public interface EmployeeRepository extends JpaRepository<Employee, Integer> {

    Page<Employee> findByRole_RoleName(String roleName, Pageable pageable);
}

// Usage in service:
public Page<Employee> getEmployeesByRole(String roleName, int page, int size) {
    Pageable pageable = PageRequest.of(page, size, Sort.by("surname").ascending());
    return employeeRepository.findByRole_RoleName(roleName, pageable);
}
```

---

### 6.3 Add Auditing

Enable automatic `createdDate`, `lastModifiedDate`:

```java
@Entity
@EntityListeners(AuditingEntityListener.class)
public class Employee {

    @CreatedDate
    private LocalDateTime createdDate;

    @LastModifiedDate
    private LocalDateTime lastModifiedDate;

    // ... other fields
}
```

Enable in configuration:
```xml
<jpa:auditing/>
```

---

## Benefits Summary

### Code Reduction
- **Before:** ~800 lines (DAOs + Repository implementations + tests)
- **After:** ~150 lines (Repository interfaces only)
- **Savings:** ~650 lines of code eliminated

### Features Gained
✅ Built-in CRUD operations
✅ Type-safe query methods
✅ Pagination support
✅ Sorting support
✅ Custom query support (@Query)
✅ Transaction management
✅ Auditing support
✅ Integration test support
✅ Exception translation
✅ Connection pooling (HikariCP)

### Quality Improvements
✅ Eliminates incomplete implementations (EmployeeDao.retrieveEmployee returning null)
✅ Eliminates unimplemented methods (UserDao.saveUser throwing exception)
✅ Consistent data access approach (pure JPA, no mixed JDBC)
✅ Proper transaction boundaries
✅ Better exception handling
✅ Testable with TestEntityManager

---

## Risk Mitigation

### Rollback Plan
Keep old DAOs in a separate branch until migration is fully validated in production.

### Incremental Migration
Migrate one entity at a time:
1. Week 2: Employee
2. Week 2: Project
3. Week 3: Client
4. Week 3: User
5. Week 3: AppInfo

Test thoroughly after each entity migration before moving to the next.

---

## Success Criteria

1. ✅ All 17 DAO files deleted
2. ✅ All services use Spring Data repositories
3. ✅ 100% test coverage for repositories
4. ✅ All unit tests pass
5. ✅ All integration tests pass
6. ✅ Application boots without errors
7. ✅ All REST endpoints functional
8. ✅ Performance equal or better (HikariCP improves connection handling)

---

## Timeline Summary

| Week | Phase | Deliverables |
|------|-------|-------------|
| 1 | Foundation | Dependencies upgraded, Spring Data configured |
| 2 | Repositories | All 5 Spring Data repositories created |
| 3 | Services | All services updated with @Transactional |
| 4 | Testing | Repository tests, service tests, integration tests |
| 5 | Cleanup | Old code deleted, validation complete |
| 6+ | Optional | Advanced features (pagination, auditing, etc.) |

---

## Conclusion

This migration eliminates a significant amount of boilerplate code, removes the unnecessary Repository-DAO double layer, and brings the application in line with modern Spring Data practices. The result is a cleaner, more maintainable codebase with better test coverage and built-in features like pagination, sorting, and proper transaction management.