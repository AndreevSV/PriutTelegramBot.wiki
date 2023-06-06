# Создание Web-приложения Telegram-бота на Java

***

_Создайте свое собственное Web-приложение с Telegram-ботом с помощью Java_

## Для начала вам необходимо ознакомиться с официальной документацией и библиотеками, используемыми для создания Web-приложений и разработки  Telegram-ботов

+ Что такое боты? Можно прочитать об этом [здесь](https://core.telegram.org/bots)
+ Ознакомиться с официальной документацией библиотеки, используемой для разработки Telegram-ботов, можно [здесь](https://core.telegram.org/bots/api)
+ Библиотеки, используемые для написания Web-приложения и Telegram-бота на Java:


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
```

