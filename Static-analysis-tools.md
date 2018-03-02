Ádette biz kod jazǵanımızda qátelersiz jazıwǵa háreket etemiz. Biraq, qálegen jerde qáleseń-qálemeseń qáteler ushırap turadı. **Static analysis tools (keyinshelik SAT)** dep jazılǵan kodtı statik xalda qátelerge tekseretuǵın ásbaplarǵa aytıladı. Máselen, tómendegi kodtı alayıq:

```
for(int i=0;i<3; i++ )
   Log.d("test", "i = " + i);
```
Ulıwma alǵanda, bul kodta kompilyator kózi menen qarasaq hesh qanday qáte joq. Biraq jaqsılap itibar bergen bolsańız, bul jerde kózge kóriner-kórinbes mayda kritikalı bolmaǵan qáteler bar. Máselen, **checkstyle** degen SAT mınanday qátelerdi tapqan:

![checkstyle-error](https://user-images.githubusercontent.com/8268042/36895222-4945a1d8-1e62-11e8-9d43-840bdd22d40c.png)

Siz kútkenbedińiz usı eki qatar kodtan 9 qáte shıǵadı dep :-)? Tapqan qátelerden bir ekewin kórip shıǵayıq. Eń birinshi qátede `for`da hámme waqıt figuralı qawıs (`{}`) paydalanılıwı kerek deydi. Qalǵan qátelerdiń derlik hámmesi bos orın (space) qoyılmaǵanlıǵın kórsetpekte. Eger joqarıdaǵı kodtı aytılǵan boyınsha durıslasaq, mınanday boladı:

```
for (int i = 0; i < LENGTH; i++) {
    Log.d("test", "i = " + i);
}
```

Bul jerde orınlı soraw tuwılıwı múmkin, eger bul qáteler baǵdarlamanıń islewine tásir etpese, buǵan bunsha itibar qaratıw shártpeken? Bir qarastan shárt emeske usaydı, biraq uzaq keleshekti kózlesek, álbette bunday qátelerdi dúzetiw kerek. Bul qáteler birinshi náwbette kodtıń oqılıwına tásir etedi (readibility), yaǵnıy kod iyeside biraz waqıt ótkennen keyin yaki basqa bir adam qaraǵanda kodtı oqıw qıynlasıwı ya ástenlesiwi múmkin. Basqa bir itibar qaratatuǵın jeri, kishi girim, onsha kózge túspeytuǵın qáteler waqtında durıslanbasa, waqıttıń ótiwi menen úlken mashqalalarǵa alıp keliwi múmkin.

Usınday keri hádiyseleriń aldın alıw ushın bul proektte SAT ornatıldı. SAT bir neshe túrleri bar, solardıń eń kóp tarqalǵanları:
* [Checkstyle](https://github.com/checkstyle/checkstyle)
* [FindBugs](http://findbugs.sourceforge.net/)
* [PMD](https://pmd.github.io/)
* [Lint](https://developer.android.com/studio/write/lint.html)

Álbette, bul ásbaplar menen endi 100% qátesiz kod jazamız dep bolmaydı, sebebi bular tek tildiń sintaksisine baylanıslı bolǵan qátelerdi tabadı, al baǵdarlamańızǵa tiyisli bolǵan logikalıq qáteni taba almawı múmkin. Biraq, sondada bunıń úlken járdemi bar hám bul óz náwbetinde siziń taza hám durıs kod jazıw qábiletińizdide asıradı.