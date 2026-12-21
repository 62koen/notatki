## Praktyczne rady
- Wszystkie pliki są w jednym folderze. Jeśli zdjęcia są np. w folderze `pliki1`, skopiuj je do swojego.
- Przed nagraniem na płytę sprawdź, czy strona działa XD
## SQL
#### Losowanie
na końcu:
```sql 
ORDER BY RAND()
```
#### Brak powtarzania się
```sql
SELECT DISTINCT
```
## PHP
#### Wyświetlanie dwóch rekordów osobno
```php
$array1=mysqli_fetch_array($query);
$array2=mysqli_fetch_array($query);
```
potem w tabeli (prostsza metoda):
```php
<td><?= $array1[2] ?></td>
```