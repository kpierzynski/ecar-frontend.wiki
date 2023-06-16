## Stack
Język: JavaScript, HTML, CSS

Baza danych: MongoDB, Mongoose

Front-end: Svelte

Inne: NodeJS, POSTMAN


## Uruchomienie:
0\. Usuwamy wszystkie MongoDB i wszystkie NodeJS zainstalowane wczesniej na kompie, w panelu sterowania -> programy i funkcje\
1\. NodeJS: <https://nodejs.org/dist/v18.15.0/node-v18.15.0-x64.msi>\
1.1 Uruchamiamy instalke, akceptujemy warunki umowy\
1.2 Zostawiamy domysla sciezke, podczas wyboru elementow do instalacji, markujemy corepack manager i Online documentation jako "Feature will be installed when required"\
1.3 W nastepnym kroku odznaczamy "Automatically install the necessary tools. Note that..."\
1.4 Klikamy Install\
2\. MongoDB: <https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-6.0.4-signed.msi>\
2.1 Note: Ten instalator zainstaluje rowniez MongoDB Compass, program do wizualnego przeglądania bazy\
2.2 Wybieramy "Complete" wersje instalacji.\
2.3 Instalujemy MongoDB jako usluge (service) i wybieramy "Run service as Network Service user". (Zostawiamy wszystko domyslne)\
2.4 Zaznaczamy "Install MongoDB Compass"\
2.5 Klikamy Install\
3\. Repozytoria Gita\
3.1 <https://github.com/kpierzynski/ecar-backend/tree/dev>\
3.2 <https://github.com/kpierzynski/ecar-frontend/tree/dev>\
3.3 Dla obu linkow klikamy zielony przycisk "<>Code" i wybieramy "Download ZIP"\
3.4 Note: linki prowadza bezposrednio do branch'a dev, nie do mastera.\
3.5 Wypakowujemy zipy.\
3.6 Wchodzimy do folderu ecar-backend-dev\
3.6.1 W tym folderze znajduje się plik .env.defaults\
3.6.2 Nalezy go zduplikowac (kopiuj, wklej), i zmienic nazwe kopii na .env\
3.6.3 Otwieramy plik .env w notatniku\
3.6.4 Plik ten sluzy do konfiguracji sekretow i ustawien, ktorych nie powinno byc w repo\
3.6.5 Wpisujemy PORT na 3000, tj PORT=3000\
3.6.6 Uzupelniamy analogicznie EMAIL i EMAIL_PASSWORD (email i haslo sa na trello)\
3.6.7 Zapisujemy plik i zamykamy notatnik\
3.7 Przytrzymujac lewy shift i naciskajac prawy przycisk myszy na wolne miejsce w folderze wyswietli sie okno dialogowe, wybieramy "Open PowerShell window here" lub "Otworz tutaj okno programu PowerShell"\
3.8 W konsoli wpisujemy komende: npm install\
3.9 Zainstaluje ona wszystkie niezbedne moduly i dependency.\
3.10 Przykladowy output tej komendy:
> added 524 packages, and audited 525 packages in 21s\
> 48 packages are looking for funding\
> run `npm fund` for details  found 0 vulnerabilities

3.11 W konsoli (tej samej) wpisujemy: npm start\
3.12 Ta komenda uruchomi server.\
3.13 Przechodzimy do folderu ecar-frontend-dev\
3.14 Wykonujemy kroki 3.7-3.12 (otwierajac druga konsole)\
3.15 W konsoli od frontu powinnien pojawic sie adres url www, pod ktorym mozna obejrzec strone (prawdopodobnie bedzie to <http://localhost:5173/ecar-frontend>)