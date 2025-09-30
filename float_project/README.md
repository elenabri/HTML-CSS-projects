## Проект состоит из трех страниц: home, about, contact


## Reset
*{ Стандартный сброс настроек}
## Main Styling (Элементы, у которых нет класса или id) 
html,body {
  шрифт
}

a {Добавлем цвет и убираем подчеркивания у ссылок}

h1, h2, h3 {внутренний отступ снизу}

p {внешний отступ}
## Utility Classes используется по несколько раз на каждой странице (расположение контейнера, выделение текста и заголовка цветом и жирным, кнопки, .clr)

.container {
  margin: auto; - выравниваем по середине
  Устанавливаем ширину (при сжатии может меняться)
  overflow: auto; видим фон, несмотря ни на что (фон у родителя)
  внутренний отступ
}

.text-primary {Оранжевый цвет для выделения нескольких слов}

.lead {Для увеличенного текста}

.l-heading {Для увеличенного заголовка}

.btn {
Копка черного цвета

Мы нахотим, чтобы кнопка растянулась по всей ширине(Block) но и хотим inline => display: inline-block

По сравнению с display: inline, основным отличием является то, что display: inline-block позволяет задавать ширину и высоту элемента.

По сравнению с display: block, основным отличием является то, что display: inline-block не добавляет разрыв строки после элемента, поэтому элемент может сидеть рядом с другими элементами.

У кнопок по-умолчанию есть границы => убираем их

pointer при наведении

}

.btn:hover { Добавляем цвета для наведения }

.btn-light { кнопка светлого тона }

.bg-dark .bg-light .bg-primary - Три основных фона

.clr {clear: both;} - Т.К использовали flow


## Padding по оси y  
.py-1 .py-2 .py-3



## Navbar(навигация наверху: цвет, ul, li, a)
#navbar { 
  Устанавливаем цвет фона и цвет текста(заголовка)
  
  overflow: auto; => фон будет любом случае
}

#navbar a {Цвет ссылок навигации}

#navbar h1 { Хотим лого слева float: left;}

#navbar ul {Хотим ul справа float: right; и без точек у li}

#navbar ul li { Хотим li в строчку float: left;}

#navbar ul li a {
  Делаем a отдельными блоками display: block;
  
  text-align: center;
}

#navbar ul li a:hover, 
#navbar ul li a.current {
  цвета при наведении и выделение текущей страницы
}
## Showcase(картинка и заголовок домашней страницы)
#showcase {Картинка, как фон, растянутая на весь блок, нужной нам высоты}

#showcase .showcase-content {Текст: белый+по центру}

#showcase .showcase-content h1 {
  Размер заголовка
}

#showcase .showcase-content p {
  Размер параграфа
}


### Home


![Home](./md_img/home.png )

#home-info {Устанавливаем размер блока}

#home-info .info-img { Картинку налево float, заполнить свой блок полностью}

#home-info .info-content {
Текстовый блок направо, текст по центру
 


overflow: hidden - Если что-то выходит за пределы не добавлять знак прокрутки
}

#home-info .info-content p {
 отступ текста снизу
}
#### Features(три блока с иконами)
.box {
  float: left;
  Три блока располагаем горизонтально
}

.box i {
 отступ текста снизу
}

### Info
![Info](./md_img/info.png )

#### About Info
#about-info .info-right {
float справа
}

#about-info .info-right img {
 Img inline element => использовать margin:auto не сможем => display: block;
}

#about-info .info-left {
  float: слева
}

#### Testimonials(отзывы посетителей)
#testimonials {
 Уставлявшем размер блока
Добавляем фото как фон
center/cover => будет показан полностью
}

#testimonials h2 {
 Заголовок белого цвета по середине 
}

#testimonials .testimonial {
  Отзывы:
Округляем border-radius: 5px;
Делаем полупрозрачными opacity
}

#testimonials .testimonial img {


 Портреты:
Уменьшаем по ширине, округляем
Слева по-умолчанию (float: left; писать необязательно)
}

### Contact
![Contact](./md_img/contact.png )

#### Форма
#contact-form .form-group {
  отступ снизу
}

#contact-form label {
  display: block;
}

#contact-form input, 
#contact-form textarea {
Ширина формы по всей величине блока, серого цвета

}

#contact-form textarea {
  высота полей
}

#contact-form input:focus, 
#contact-form textarea:focus {
Границы становятся голубого цвета по умолчанию, исправим
}
#### Footer
#main-footer {
  Выравниваем по-середине
}

### Mobile
![Mobile](./md_img/mobile.png )
### В html файле добавляем CSS через 
< link rel="stylesheet" media="screen and (max-width: 768px)" href="css/mobile.css">

### mobile.css
#### Меню
#navbar .logo {
У всех элементов navbar убираем float
Все по-центру
}

#navbar ul, #navbar ul li {
  float: none => ul вертикально и по центру
}

#navbar ul li a {
  Ссылки отделены друг от друга линиями 
}
### Home
Проблема: слишком мелко, текст выходит за пределы блока 

#home-info {
У самого блока (картинка+текст)из дух увеличиваем высоту}

#home-info .info-img { Картинку вообще убираем}

#home-info .info-content { У контекста убираем  float и расширяем }

.box {
Убираем float(столбики в колонну) и расширяем
}

#### About

#about-info .info-right, #about-info .info-left {
Убираем float и расширяем оба элемента
}

#about-info .info-right {
  
Картину опустим чуть ниже
}

.l-heading {
  Заголовок по центру
}



#### Contact (три гориз. блока в столбик)
#contact-info .box {
  Нам не нужно отдельно размешать их вертикально(этот класс отредактировали выше)

Добавим пунктирные границы
}

