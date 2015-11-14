###Ответ на задание 1

При выполнении задания использовал шаблоны проектирования одиночка, ленивая загрузка, фабрика, особый случай.
Может я где и перевыполнил что, т.к я сейчас в отпуске и можно сказать "дорвался" до кода.
Посмотреть код можно по следующий ссылке.
[https://github.com/guitarman077/yell](https://github.com/guitarman077/yell)
###Ответ на задание 2

Предлагаю использовать тип связи много ко многим т.к у книги может быть несколько авторов.
Таблицы: 
   books (id, title)
   authors(id, name) 
   books_authors(book_id, author_id) 

###Ответ на задание 3 
`SELECT 
   type, 
   value
FROM instances 
WHERE id IN (	SELECT 
        		MAX(id) 
          	FROM instances 
          	GROUP BY type
          )`

