Welcome to the storprojekt20 wiki!

16/1 - Idag har jag skapat min github, laddat ner lite grejer och planerat hur jag ska lösa en funktionalitet, hur jag ska skapa nya diskussionstrådar för varje låt och även kunna sortera kommentarer efter nyast kommenterat istället för först kommenterat. 

6/2 - Har börjat tänka på att jag kommer behöva ändra mina routes så "Restful routes" sättet. Eftersom jag började detta projektet lite innan vi formellt började med det lägger jag till lite av vad jag har gjort innan jag började med dokumentationen. Jag började med att skriva ner vad jag behövde till min hemsida. Jag var väldigt säker på att jag ville göra någon typ av musikforum-hemsida. Eftersom jag hade en vision av att alla skulle kunna lyssna på allas musik så behövde jag en public mapp som höll i all musik. Jag började med att göra en framsida som laddade upp alla filer som låg i public mappen (fortsättning kommer). Jag skapade även ett sätt att verifiera inloggning och lagra användare i min databas (authentication). 

5/3 - Jag har skapat ett kommentarsystem där man även kan svara på kommentarer så att det skapar kommentarstrådar. För varje låt så är det även olika kommentarstrådar. Kardinaliteten mellan kommentarerna och låtarna bör även vara många till många relation. Skapade även ett sätt att ladda upp musikfiler samt profilbilder till en publicmap och samtidigt relatera dessa till vissa attributer i tabellen.

12/3 - Skapade en profil där man kan se vilka kommentarer som är ens egna, i vilken låt de ligger samt även vilka låtar man själva laddat upp. Dessa har även en del av CRUD system på sig, men inte fullt ut. På kommentarerna kan man reada, creata och uppdatera. Låtarna kan man skapa, reada(lyssna på) och deleta. Tillsammans är de hela CRUD.

16/4 - Påbörjade dokumenation av min controller, app.rb. Saker jag behöver göra är : Implementera ett kategorisystem så att jag får många till många relation. Behöver även överföra validering och databasinteraktion till min model.rb som just nu är tom.

24/4 - Gjorde klart model.rb

26/4 - Gjorde en major remake på hur jag läser in musikfilerna och visar dem. Innan behövde jag starta om servern varje gång jag ville se de nya låtarna på hemsidan vilket va rätt så suboptimalt. Nu använder jag "before-funktionen" som laddar om alla filerna varje gång jag ändrar flik eller något sånt. Det va den stora förändringen jag gjorde.