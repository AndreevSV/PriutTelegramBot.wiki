# Создание Telegram-бота c web-панелью на Java

Web-панель - это функциональное и практичное решение для ботов с большим объёмом данных. Вариативность наполнения и наглядность помогут более эффективно и оперативно осуществлять администрирование. 

***

## Что такое web-панель? Какой функционал она подразумевает? 

Web-панель (или web-админка, или admin-панель) - это специально написанный веб-сайт, предназначенный для удобства управления чат-ботом. 
В веб-админке можно просматривать разделы бота, добавлять в них данные, а также редактировать, сохранять или удалять данные.

***

_Создайте для своего бизнеса или хобби Telegram-бота с web-панелью с помощью Java_

## Ознакомиться с официальной документацией и библиотеками, используемыми для создания Telegram-ботов с возможностью web-администрирования

+ Что такое боты? Можно прочитать об этом [здесь](https://core.telegram.org/bots)
+ Ознакомиться с официальной документацией библиотеки, используемой для разработки Telegram-ботов, можно [здесь](https://core.telegram.org/bots/api)
+ Об отображении наследования сущностей в Hibernate можно почитать [здесь](https://www.baeldung.com/hibernate-inheritance)
+ Документация по Telegram Bot API [здесь](https://core.telegram.org/bots/api)
+ Библиотеки, используемые для написания Telegram-бота с web-панелью на Java:


```java
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.liquibase</groupId>
            <artifactId>liquibase-core</artifactId>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>com.github.pengrad</groupId>
            <artifactId>java-telegram-bot-api</artifactId>
            <version>6.7.0</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-ui</artifactId>
            <version>1.7.0</version>
            </dependency>

```

