# Stel Mail merge op vir kwartaal punt verslae #

Hier word stap vir stap verduidelik hoe om die kwartaal punt klaslys, wat gebruik moet word om die verslae te genereer, te verwys .

## Oopmaak van dokument ##
Nadat die dokument oop gemaak was, moet die SQL funksies aktiveer word.
Klik YES in die venster wat oop maak:

https://raw.githubusercontent.com/wiki/JanusErasmus/kwartaal-punte/allowSQL.jpg](https://raw.githubusercontent.com/wiki/JanusErasmus/kwartaal-punte/allowSQL.jpg)

### Excel file word nie gevind nie ###
Wanneer die volgende venster oop maak, beteken dit dat die Excel klaslys nie meer op dieselfde plek is nie...

https://raw.githubusercontent.com/wiki/JanusErasmus/kwartaal-punte/notFindObject.JPG

Klik OK. Die volgende venster wil dan he die Excel file moet gegee word. Maak hom net toe, deur Cancel te klik.

https://raw.githubusercontent.com/wiki/JanusErasmus/kwartaal-punte/linkProperties.JPG

Die volgende fout sal dan vertoon word:

https://raw.githubusercontent.com/wiki/JanusErasmus/kwartaal-punte/databaseError.JPG

Maak maar net toe...
Die volgende venster maak dan oop wat ons toe laat om na die regte Excel kalslys te Browse:

http://wiki.kwartaal-punte.googlecode.com/git/findDatabase.JPG

  * Browse na waar die regte klaslys is.
  * Die regte tabel moet dan geselekteer word.
    * Kies die derde tabel van bo af, Die eerste twee is die 'view' opstellings...
  * Die form behoort dan oop te maak met die klaslys name daarin

Volg die stappe [hier](mail_merge_klaslys.md) om die name in klaslys te kies wat gegenereer moet word


