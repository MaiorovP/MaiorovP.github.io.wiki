## [Отчет по курсовой работе](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KursMaiorov.pdf)
## Тема ВКР: "Разработка средств информационной поддержки для центра технических систем безопасности".
**Объект исследований:** средства проектирования и продвижения веб-сайтов.

**Предмет исследований:** средства информационной поддержки процессов деятельности центра технических систем безопасности.

**Точка зрения:** директор 

**Цель моделирования:** определение процессов, на основе которых будут созданы средства информационной поддержки. <br>

### Процессы верхнего уровня:
* А0 Деятельность центра технических систем безопасности
* А1 Управление средствами информационной поддержки
* А2 Обработка заявки 
* А3 Выполнение работ по установке и настройке
* А4 Обслуживание клиента
### Блок А0:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/01_A0.jpg)
<BR>

### Декомпозиция блока А0:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/02_A0.jpg)
<BR>

### Декомпозиция блока А1:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/03_A1.jpg)
<BR>

### Декомпозиция блока А2:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/07_A2.jpg)
<BR>

### Декомпозиция блока А3:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/09_A3.jpg)
<BR>

### Декомпозиция блока А4:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/10_A4.jpg)
<BR>
### Определение основных средств автоматизации:
* Определение конфигурации технических средств (рабочие станции, серверы, другое оборудование) - ПК клиента, веб-сервер, сервер приложений, сервер БД.
* Определение конфигурации программных средств (одноуровневые, многоуровневые, встроенные, распределенные) - Многоуровневая.
* Определение допустимых видов хранилищ и их размещения - ПО на сервере, база данных на сервере.

### DFD-декомпозиция блока А11:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/04_A11.jpg)
<BR>

### DFD-декомпозиция блока А12:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/05_A12.jpg)
<BR>

### DFD-декомпозиция блока А13:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/06_A13.jpg)
<BR>

### DFD-декомпозиция блока А21:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/PicKR/08_A21.jpg)
<BR>

ERD для всех потоков: [Код](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/erdlPotok.txt)
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/erdPotok.png)
<BR>

ERD для всех ролей: [Код](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/erdRol.txt)
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/erdRol.png)
<BR>

ERD для всех модулей: [Код](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/erdModul.txt)
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/erdModul.png)
<BR>

## Определение числовых показателей для трудозатрат на разработку программных средств
Сравнение процессов до автоматизации и после:
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/math04.jpg)

Определение числа и сложности функциональных точек для модулей и хранилищ
![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/math01.jpg)
<br>

Расчет сложности разработки методом FPA/IFPUG.

![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/math02.jpg)
<br>
Расчет трудозатрат на разработку «с нуля» методом COCOMO II.

![none](https://github.com/MaiorovP/MaiorovP.github.io/blob/master/KR/math03.jpg)