###Ответ на задание 1

Посмотреть код можно по следующий ссылке.
[https://github.com/guitarman077/yell-test](https://github.com/guitarman077/yell-test)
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
WHERE date IN (	SELECT 
        		MAX(date) 
          	FROM instances 
          	GROUP BY type
          )`

