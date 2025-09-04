# Angular-Spring Boot Ecommerce

**Note:** This project focuses on Spring Security implementation and Stripe integration and does not include a focus on the UI.

## Getting Started

### Prerequisites

- Java 17
- Maven
- Angular
- MS SQL Server Database
- Stripe Secret Key

**1. Clone the repository:**
```shell
git clone https://github.com/dhruvpatel1403/purchase_Ecommerce_webapp.git
```

### Angular Frontend
**1. Navigate to the `frontend` directory:**
```shell
cd frontend
```

2. Install dependencies
```shell
npm install
```

### Spring Boot Backend

**1. Navigate to the `backend` directory:**
```shell
cd backend
```

**2. Build the app:**
```shell
mvn clean install
```

## MS SQL Server Database / Stripe
**1. Modify `application.yml`:**
```shell
spring:
  datasource:
    driver-class-name: com.microsoft.sqlserver.jdbc.SQLServerDriver
    url: YOUR_DATABASE_CONNECTION_URL
    username: YOUR_DATABASE_USERNAME
    password: YOUR_DATABASE_PASSWORD
  jpa:
    show-sql: true
    properties:
      hibernate.dialect: org.hibernate.dialect.SQLServerDialect
    hibernate:
      ddl-auto: update
stripe:
  secret-key: YOUR_STRIPE_SECRET_KEY
```

---

## 🔐 Security

- JWT-based authentication with **Spring Security**  
- Role-based access control (**User, Admin**)  
- Environment-based secret management to avoid exposing sensitive keys  
- Protection against common vulnerabilities (**SQL injection, CSRF, XSS**)  

---

## 🧪 Testing

- **JUnit** for backend unit testing  
- **Jasmine/Karma** for Angular frontend testing  
- **Postman / REST Assured** for API validation  
- Stripe test environment with official [test cards](https://stripe.com/docs/testing)  

---

## 📈 Future Enhancements

- Product categories and advanced filtering  
- Order history with invoice generation  
- Enhanced UI/UX with **Angular Material**  
- Docker support for containerized deployment  
- Continuous integration pipeline for automated builds and tests  

