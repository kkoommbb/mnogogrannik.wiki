## Модели

### Задача
* название - rich text
* условие - text
* ответ - text
* указание - text
* решение - rich text
* автор(ы) - tag
* источник - tag
* год - datetime.year
* номер - integer
* сложность - text
* класс младший - integer
* класс старший - integer
* категория (школьные/олимпиадные/исследовательские) - choice
* темы - hierarchy tags
* дополнительные теги - tags
* дополнительная информация - rich text
* исходники картинок - multiple files

### Объявление

* name - text
* content - rich text
* ts - datetime

### Занятие

* name - text
* content - rich text
* ts - datetime
* used problems - manytomany(Problem)
* сложность - text
* класс младший - integer
* класс старший - integer
* категория (школьные/олимпиадные/исследовательские) - choice
* темы - hierarchy tags
* дополнительные теги - tags
* дополнительная информация - rich text


### Сюжет

### Страница с фотками с занятиями

## Представления

* Главная -- список последних задач (пока, а потом вручную отобранные)
* Страница каждой задачи
* Страница крутилок поиска
* Результат поиска


## Прочее

Теги и вообще категоризацию делать с помощью [этого](http://radiac.net/projects/django-tagulous/documentation/introduction/#features)

Редактор [вот этот](https://github.com/django-ckeditor/django-ckeditor/blob/master/README.rst)