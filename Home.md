### **Žaidimas NoReturn**

# Komanda DasAnanas
Nariai: 
* Rokas Šimkūnas - daiktų ir priešų dizaineris, programuotojas
* Ieva Gaspariūnaitė - lygių ir veikėjų dizainerė, testuotoja
* Liutauras Jasevičius - garso dizaineris, programuotojas
* Dainius Petraitis - programuotojas
# Techninė užduotis
Žaidimas sukurtas naudojantis „Unity“ žaidimų kurimo varikliu. Suprogramuotas naudojant C# kalbą. Projekto organizavimui naudota „Jira“. Komandos komunikacija vyko per „Discord“ rašinėjimosi platforma.

Užduoties tikslas sukurti pilną 2D žaidimą, kuriame žaidėjas turi tikslą išgelbėti pasaulį, gali paimti reikiamus daiktus ir naudoti juos įvairiose situacijose. Pagrindiniai dalykai, padaryti žaidime:
- Inventoriaus sistema
- Daiktų sąveika su žaidėju ir kitais objektais, žaidėjui turint daiktą
- Žaidėjo ir priešų puolimo logika
- Sukurtas lygių, priešų ir daiktų dizainas
- Sukurta muzika, įdėti garso efektai

# Testavimas
Pagrindinio ir ESC lango testavimas

![esc](https://github.com/user-attachments/assets/afce5c54-a528-4a54-b263-a0940d34d5c1)

Sąveikos su interaktyviais daiktais testavimas
<html>
<body>
<!--StartFragment-->
NR | Veiksmas | Hipotezė | Rezultatas
-- | -- | -- | --
1 | Prieinama prie interaktyvaus daikto | Bus parodomas tekstas, nusakantis, kokia yra galima sąveika su daiktu. | Hipotezė pasitvirtino
2 | Esant prie stalo ateities bazėje, paspaudžiamas F klavišas | Žaidėjui bus pridedama būklės taškų, kuriuos indikuoja būklės juosta. | Hipotezė pasitvirtino
3 | Bandoma atidaryti arba uždaryti atrakintas duris | Uždarytos durys atsidarys, atidarytos – užsidarys. | Hipotezė pasitvirtino
4 | Bandoma atrakinti duris, neturint parinkto tinkamo rakto | Durys neatsidarys ir neatsirakins. Bus parodomas pranešimas, kad žaidėjas nėra pasirinkęs tinkamo rakto. | Hipotezė pasitvirtino
5 | Bandoma atrakinti duris, turint parinktą tinkamą raktą | Durys atsirakins ir bus	parodomas pranešimas, kad durys buvo atrakintos. | Hipotezė pasitvirtino
6 | Bandoma taisyti laiko mašiną neturint pasirinkto taisymui skirto daikto | Laiko mašina nepasikeis ir bus parodomas pranešimas, kad žaidėjas nėra pasirinkęs taisymui skirto daikto. | Hipotezė pasitvirtino
7 | Bandoma taisyti laiko	mašiną, turint parinktus vamzdžius | Laiko mašinoje atsiras	papildomi vamzdžiai. Pasikeis portalo išvaizda. | Hipotezė pasitvirtino
8 | Bandoma taisyti laiko mašiną, turint parinktus krumpliaračius | Pasikeis portalo išvaizda. | Hipotezė pasitvirtino
8 | Bandoma taisyti laiko mašiną, turint parinktą kuro bakelį | Jei laiko mašinoje yra pridėti vamzdžiai, jie pradės judėti. Pasikeis portalo 	išvaizda. | Hipotezė pasitvirtino
10 | Laiko mašina pilnai pataisyta | Pasikeis tekstas, nurodantis, kokia yra galima sąveika su laiko mašina. Sąveikaujant su mašina bus pakeičiamas lygis. | Hipotezė pasitvirtino
11 | Bandoma skaityti laiškelį praeities lygyje | Ekrane bus parodomas tekstas, kuriame galima matyti laiškelio turinį. Po kurio laiko tekstas pradings. Laiškelį bus galima skaityti pakartotinai. | Hipotezė pasitvirtino
12 | Bandoma pastatyti	anti-apokaliptinį prietaisą jam skirtoje vietoje | Prietaisas bus pastatomas ant žemės ir matysis jo išsiskleidimas. | Hipotezė pasitvirtino

<!--EndFragment-->
</body>
</html>

Inventoriaus testavimas

![inv](https://github.com/user-attachments/assets/2e817415-91b0-45ce-a9fa-d4259d4586fd)

Priešų testavimas

![prieš](https://github.com/user-attachments/assets/89f5c35d-b9c5-420c-96d7-c9a850e7405a)

# Naudotojo dokumentacija
Pasileidus žaidimo vykdomąjį failą bus matomas pagrindinis meniu. Jame matomi trys mygtukai: Play, Options ir Quit. Mygtukas Play paleis patį žaidimą, Options atidarys nustatymų langą, kuriame bus galima keisti garsą. Quit uždarys žaidimą.
![Screenshot 2025-05-25 100134](https://github.com/user-attachments/assets/48924398-df1d-42c5-9c38-0d6e3ca34673)


## Ateitis
Paleistas žaidimas prasidės ateities lygyje, kur matosi prie bazės esantis ateities veikėjas. Veikėją žaidėjas gali valdyti su WASD klavišais. Su durimis ir daiktais saveikaujama spaudžiant F klavišą. Žaidėjas taip pat turi gyvybių rodiklį ir inventorių, matomą po gyvybėmis. Per inventoriaus langelius galima eiti klavišais 1-9. Žaidėjo pasirinktas langelis bus pageltonavęs. Jei pasirinktame langelyje yra ginklas, juo galima pulti spaudžiant E klavišą.

![Screenshot 2025-05-25 102534](https://github.com/user-attachments/assets/eab88b5c-ff3c-40d6-a0b1-da2468e0b5d4)


### Bazė
Bazės viduje yra ginklai (peilis ir ietis), būdas pasigydyti ir laiko mašina, kurią reikia pataisyti.
![Screenshot 2025-05-25 103947](https://github.com/user-attachments/assets/f7715d3a-bf8c-4c2b-8b2c-429ebc313fba)

![Screenshot 2025-05-25 104039](https://github.com/user-attachments/assets/7d87e2fc-ddde-478e-b118-6abc46152089)

![pickupknife](https://github.com/user-attachments/assets/e9268dc7-96ce-427e-b061-d0d845964c8e)

![pickupspear](https://github.com/user-attachments/assets/36886436-32ca-4467-9682-79942188604b)


### Laiko mašinos pataisymas
Pataisyti laiko mašinai reikia trijų daiktų: degalų kanistro, vamzdžio ir krumpliaračio

Kanistaras randamas degalinėje:
![gasstation](https://github.com/user-attachments/assets/4ebae382-8e38-416e-9963-d1e29561dede)

![fuelcansiter](https://github.com/user-attachments/assets/1b40a0b9-c9c1-48c1-a4ef-53d8c613b080)

Vamzdis ir krumpliaratis randami parduotuvės viduje:
![mallo](https://github.com/user-attachments/assets/7db7dda3-4840-465a-80b6-52d51b638175)

![pipes](https://github.com/user-attachments/assets/88def192-89d4-48c7-8d49-770086e69b78)

![cog](https://github.com/user-attachments/assets/8c7a05b2-52ae-42a6-a9ea-09819cb01464)


Pataisius laiko mašiną, ja bus galima pasinaudoti pereiti į praeities lygį.
![fixed machine](https://github.com/user-attachments/assets/347507c7-dde3-4b00-a686-266a86df7a5a)

 
### Durys
Kai kurios durys lygyje bus užrakintos. Joms atrakinti reikės rakto arba spynų atrakiklio. Tam tikras duris atrakinti galima tik su konkrečiu daiktu.

![key](https://github.com/user-attachments/assets/d56d107c-bf83-4003-8b58-fe92cc6fa763)
![lockpick](https://github.com/user-attachments/assets/b180c85f-41a8-479d-82f5-d77434266554)
![wrongitem](https://github.com/user-attachments/assets/c1839a0d-9809-4c34-af6f-511ea919027d)

### Priešai
Ateities lygyje yra dviejų tipų priešai: šunys ir robotai.

![dog](https://github.com/user-attachments/assets/7ec234f8-46e8-4f2e-af2a-c5dff1fbbbda)
![robot](https://github.com/user-attachments/assets/56f70895-be33-4c45-a169-2ba216a1a930)

Kautis su priešais galima naudoti ir peilį, ir ietį. 


## Praeitis
Pasinaudojus pataisyta laiko mašina bus pereinama į praeities lygį. Praeities veikėjo valdymas, sąveikavimo su daiktais valdymas, ir inventoriaus langelių pasirinkimas nesiskiria nuo ateities lygių.
![past](https://github.com/user-attachments/assets/a8b1b4cf-5ed2-4980-804b-f6169a7dc7c9)

### Priešai ir ginklai
Praeityje, taip pat kaip ir ateityje, galima naudotis peiliu ir ietimi.
![weapons](https://github.com/user-attachments/assets/2f91218e-4bfb-480c-85b7-96eef5a9c33e)

Praeityje yra tik vienas priešo tipas - vilkas.

![wolf](https://github.com/user-attachments/assets/8a8db750-878b-4ea8-b1dc-4ab4f4df489e)


### Žaidimo užbaigimas
Kad užbaigtų žaidimą, žaidėjas tu paimti anti-apokalipsės prietaisą ir padėti jį nurodytoje vietoje
![pickupdevice](https://github.com/user-attachments/assets/b4b6eb91-9481-4ba0-9dbc-58218a4f215f)
![place device](https://github.com/user-attachments/assets/06524156-f59b-48e7-9828-df597b9ac40c)
