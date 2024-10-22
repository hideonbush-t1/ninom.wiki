create database ninom

CREATE TABLE user_inf( id_user int AUTO_INCREMENT PRIMARY KEY, username varchar(50), pass varchar(30), type bit, address varchar(50), avatar varchar(100), gender varchar(50), hobby varchar(200), email varchar(50));

create table product( ID_Pro int AUTO_INCREMENT PRIMARY KEY, NamePro varchar(100), NumberPro varchar(100), Picture varchar(100), CategoryPro varchar(100), DatePro varchar(100), PricePro varchar(100), DesPro varchar(100))