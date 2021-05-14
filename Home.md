1. Tworzenie obrazu docker do odpalania lokalnego: 

./mvmw spring-boot:build-image

2. Czekanie.
3. Pojawi się komunikat:

```
[INFO]     [creator]     Saving docker.io/library/app:0.0.1-SNAPSHOT...
[INFO]     [creator]     *** Images (dbda7aec9387):
[INFO]     [creator]           docker.io/library/app:0.0.1-SNAPSHOT
[INFO] 
[INFO] Successfully built image 'docker.io/library/app:0.0.1-SNAPSHOT'                    <----------- podkreślam !!!
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

4. Podkreślony tekst to nazwa obrazu której można użyć do odpalenia kontenera. Może się różnić.
```
docker run -it -p 8080:8080 app:0.0.1-SNAPSHOT
```
5. Teraz można wejść do niej używająć `localhost:8080` w przeglądarce, albo używając Postmana.

6. Postman działa w przeglądarce internetowej na ich stronie https://www.postman.com/ Zalecają posiadanie Postman Agent, który lokalnie będzie współpracował ze zdalnym postman.co przesyłając zapytania GET,POST etc. do odpalonego kontenera.

7. Alternatywą jest nieużywanie tego kontenera. Na chwilę obecnę to jest trochę taki cargo cult tbh. 