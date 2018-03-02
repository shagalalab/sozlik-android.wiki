Proektte bir funkciyanıń ústinde islew tómendegi izbe-izlikte boladı:

1. [Tapsirmalar diziminen](https://github.com/shagalalab/sozlik-android/projects/1) islemekshi bolǵan feature'dı tawip, `To do`'dan `In progress`'ke ótkizemiz
2. Githubtan aqırǵı kodlardı alamız:
```
git pull
```
3. Taza tapsırma ushın jańa "shaqa" (branch) jaratamiz, ham sol shaqaǵa ótemiz (`<feature-name>`'di isleytuǵin tapsirmani qısqasha tariypleytuǵın atamaǵa ózgertiń, máselen: **roomdi-ornatiw**):
```
git branch feature/<feature-name>
git checkout feature/<feature-name>
```
4. Tapsirmańızdı kishilew bóleklerge bóliwge háreket etiń hám hár bir bólimdi bolǵanińızda, githubqa `push` qılıń:
```
git add . # bul barlıq ózgergen fayllardi qosadi, eger barliq fayllardi push qılıw kerek bolmasa, onda birimlep yaki papka boyınsha kórsetseńizde boladı
git commit -m "Room gradle'ge qosildi"
git push
```
Tapsırmanı kishi bóleklerge bóliwden maqset, birinshiden tapsirma qalay islenip atırǵanın kóriwge boladı, ekinshiden `code review` waqtında ádewir azaytadı

5. Hár bir push qiliwdan aldin, `gradlew check` komandası (bul óz náwbetinde barlıq sazlanǵan [statikalıq analiz ásbaplardı](https://github.com/shagalalab/sozlik-android/wiki/Static-analysis-tools) júkleydi) menen tekserip koriń, ol jerde qáte bolmasa ǵana `push` qılıń, sebebi `gradlew check`ta qáteler bolsa báribir [Travis](https://github.com/shagalalab/sozlik-android/wiki/Travis-CI)ten ótpeydi.

6. Tapsırmańızdı bolıp, hámme kodińızdı `push` qılǵannan keyin [Travis](https://travis-ci.org/shagalalab/sozlik-android)te jasıl shıra kórsetse, onda Pull Request jaratıwıńız kerek boladı. Onıń ushın [Pull Requests](https://github.com/shagalalab/sozlik-android/pulls) bólimine ótiń hám `New Pull Request` knopkasın basıń. Taza ekranda `base`ke `master` shaqasın kórsetesiz, al `compare` degenge siziń ózińizdıń shaqańızdı, onnan keyin `Create pull request` knopkasın basamız. Sonnan keyin oń jaqta `Reviewer` retinde ózińizden basqa hámmeni qosıń.

7. Eger `Code review` waqtında `reviewer`ler tárepinen sorawlar ya másláhátler bolsa, onda sol PR betinde jaziladı (ilajı barınsha kommentariy berip atırǵan kod qatarınıń astına jazılǵanı jaqsı). Sorawlar yaki másláhátlerge ya juwap jazıw kerek, yamasa sol jerde aytılǵan joldı qollaw kerek. Barlıq sorawlar sheshilgennen keyin `git push` qılıw kerek boladi, eger `reviewer`ler razı bolsa, onda bul ózgerisler `master` shaqasına qosıladı. Onnan keyin qaytadan `master` shaqasına qaytip, aqırǵı ózgerislerdi alıw kerek:
```
git checkout master
git branch -d feature/<feature-name> # aldinǵı shaqanı óshiremiz
git pull
```