# Spring Dependency Injection – Student Management System

## Overview

This project demonstrates the implementation of Dependency Injection (DI) using the Spring Core Framework. It focuses on managing student information by injecting values into objects using both Constructor Injection and Setter Injection.

The application is developed as part of an academic exercise to understand the concepts of Inversion of Control (IoC) and Dependency Injection in Spring.

---

## Objectives

* To understand the concept of Dependency Injection in Spring
* To implement Constructor Injection and Setter Injection
* To configure Spring beans using XML configuration
* To configure Spring beans using Annotation-based configuration
* To retrieve and display injected values using the Spring IoC container

---

## Features

* Injection of student details such as student ID, name, course, and academic year
* Demonstration of both Constructor and Setter Injection
* Implementation using XML-based configuration
* Implementation using Annotation-based configuration
* Clean and modular project structure

---

## Technologies Used

* Java
* Spring Core Framework
* Maven (for dependency management)
* IntelliJ IDEA (recommended IDE)

---

## Project Structure

```
spring-di-student-management
│── src/main/java/org/example/
│   ├── Student.java
│   ├── MainApp.java
│   ├── MainAppAnnotation.java
│   └── AppConfig.java
│
│── src/main/resources/
│   └── applicationContext.xml
│
│── pom.xml
│── README.md
```

---

## Implementation Details

### Constructor Injection

All required fields (studentId, name, course, year) are initialized using a parameterized constructor.

### Setter Injection

Optional or modifiable fields (course, year) are injected using setter methods.

### XML Configuration

* Beans are defined in `applicationContext.xml`
* Constructor arguments and property values are injected using XML tags

### Annotation Configuration

* `@Component` is used to define the bean
* `@Value` is used for injecting values
* `@Configuration` and `@ComponentScan` are used for configuration

---

## How to Run

### Using XML Configuration

1. Load the Spring container using `ClassPathXmlApplicationContext`
2. Retrieve the `Student` bean
3. Call the display method

### Using Annotation Configuration

1. Load the Spring container using `AnnotationConfigApplicationContext`
2. Retrieve the `Student` bean
3. Call the display method

---

## Sample Output

```
Student ID: 101
Name: Divisha
Course: Information Technology
Year: 3
```

---

## Learning Outcomes

* Understanding of IoC and DI principles
* Practical implementation of Spring Core concepts
* Comparison between XML and Annotation-based configurations
* Improved understanding of loose coupling in applications

---

## Conclusion

This project successfully demonstrates how Spring Framework simplifies object creation and dependency management using Dependency Injection. It highlights the advantages of using IoC containers in building scalable and maintainable applications.

---

## Author

Divisha Mishra

---

## Note

This project is developed for academic purposes as part of a lab exercise on Spring Dependency Injection.
