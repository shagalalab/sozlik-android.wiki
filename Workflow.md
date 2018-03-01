Proektte bir funkciyanıń ústinde islew tómendegi izbe-izlikte boladı:

1. [Tapsirmalar diziminen](https://github.com/shagalalab/sozlik-android/projects/1) islemekshi bolg'an feature'di' tawip, `To do`'dan `In progress`'ke o'tkizemiz
2. Githubtan aqırǵı kodlardı alamız:
```
git pull
```
3. Taza tapsi'rma ushi'n jan'a "shaqa" (branch) jaratamiz, ham sol shaqag'a o'temiz (`<feature-name>`'di isleytug'in tapsirmani qi'sqasha tariypleytug'i'n atamag'a o'zgertin', ma'selen: **roomdi-ornatiw**):
```
git branch feature/<feature-name>
git checkout feature/<feature-name>
```
4. Tapsirman'i'zdi' kishilew bo'leklerge bo'liwge ha'reket etin' ha'm ha'r bir bo'limdi bolg'anin'i'zda, githubqa `push` qi'li'n':
```
git add . # bul barli'q o'zgergen fayllardi qosadi, eger barliq fayllardi push qi'li'w kerek bolmasa, onda birimlep yaki papka boyi'nsha ko'rsetsen'izde boladi'
git commit -m "Room gradle'ge qosildi"
git push
```
Tapsi'rmani' kishi bo'leklerge bo'liwden maqset, birinshiden tapsirma qalay islenip ati'rg'ani'n ko'riwge boladi', ekinshiden `code review` waqti'nda a'dewir azaytadi'

5. Ha'r bir push qiliwdan aldin, [checkstyle](https://github.com/shagalalab/sozlik-android/wiki/Checkstyle) menen tekserip korin', ol jerde qa'te bolmasa g'ana `push` qi'li'n', sebebi `checkstyle`da qa'teler bolsa ba'ribir [Travis](https://github.com/shagalalab/sozlik-android/wiki/Travis-CI)ten o'tpeydi.

6. Tapsi'rman'i'zdi' boli'p, ha'mme kodin'i'zdi' `push` qi'lg'annan keyin [Travis](https://travis-ci.org/shagalalab/sozlik-android)te jasi'l shi'ra ko'rsetse, onda Pull Request jarati'wi'n'i'z kerek boladi'. Oni'n' ushi'n [Pull Requests](https://github.com/shagalalab/sozlik-android/pulls) bo'limine o'tin' ha'm `New Pull Request` knopkasi'n basi'n'. Taza ekranda `base`ke `master` shaqasi'n ko'rsetesiz, al `compare` degenge sizin' o'zin'izdi'n' shaqan'i'zdi', onnan keyin 