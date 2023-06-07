# Создание Telegram-бота c web-панелью на Java

***

Web-панель - это функциональное и практичное решение для ботов с большим объёмом данных. Вариативность наполнения и наглядность помогут более эффективно и оперативно осуществлять администрирование. 

***

Web-панель состоит из разделов, соответствующих ключевым составляющим бота. Что это за ключевые разделы?

Просмотр всех данных бота, наполнения текстом, видео-фрагментами, изображениями и их редактирование. Быстрая модерация и управление пользователями бота. Добавление и изменение разделов бота, а также другие задачи.

***

_Создайте для своего бизнеса или хобби Telegram-бота с web-панелью с помощью Java_

## Для начала вам необходимо ознакомиться с официальной документацией и библиотеками, используемыми для создания Telegram-ботов с возможностью web-администрирования

+ Что такое боты? Можно прочитать об этом [здесь](https://core.telegram.org/bots)
+ Ознакомиться с официальной документацией библиотеки, используемой для разработки Telegram-ботов, можно [здесь](https://core.telegram.org/bots/api)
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
```

