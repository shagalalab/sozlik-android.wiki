Házirgi kúnde baǵdarlamalastırıw menen shuǵıllanatuǵın kompaniyalardıń kóbisi Continuous Integration, qısqasha CI sistemalarınan keńnen paydalanıp kelmekte. CI, yaǵnıy úzliksiz integraciya sisteması, bul siziń kodıńızdıń git repozitoriyina qoyǵannan baslap onı qollanıwǵa tayar bolaman degenshe islerdi avtomatlastırıwshı sistema esaplanadı.

Bunı mısal menen túsindiriw ańsatlaw. Aytayıq, ABC firmasında bir android baǵdarlaması ústinde 2 androidshı ham bir tester islep atır. Avtomatlastırmastan aldın, bulardıń islew processi tómendegishe edi:
1. `androidshi #1` kodın `git push` qıladı
2. onı `androidshi #2` kórip shıǵadı (code review), bir eki kemshilik tabadı, hám onı dúzetiwge jiberedi
3. `androidshi #1` qátelerdi durıslap, qaytadan `git push` qıladı
4. bul ret `androidshi #2`'nıń qarsılıǵı joq, ham kodtı qosıwǵa ruxsat beredi
5. endi gezek `tester`diki, ol aqirgi derekten júkleniwshi fayldı jaratadı (apk), onı qurılmaǵa ornatıp, test qılıp baslaydı hám 2-3 bag tabadı hám onı androidshi #1ge jetkeredi
6. `androidshi #1` qaytadan bul tapsırmaǵa otıradı, durıslaydı, `git push`
7. `androidshi #2` kórip shıǵadı
...

Kórip turǵanıńızday, qaytalanıwshı háreketler kóp, bulardıń kópshiligin avtomatlastırsa boladı. Máselen, CI sisteması menen joqarıdaǵı process tómendegige ózgeredi:
1. `androidshi #1` kodın `git push` qıladı
2. bul jerde CI server avtomat aqırǵı push bolǵanınan xabar aladı, hám baǵdarlamanı build qılıwdı ózi baslap jiberedi. Sonday-aq, baǵdarlamanıń ózin build qılıw menen birgelikte testlerdi (eger bar bolsa) júkleydi, jáne [statik analiz ásbaplarında](https://github.com/shagalalab/sozlik-android/wiki/Static-analysis-tools) baslap jiberedi. Joqarıdaǵı barlıq CI server háreketi nátiyjesinde, server baǵdarlamada qáte barlıǵın tabadı hám avtomat ráwishte `androidshi #1` bul haqqında eskertiledi. Itibar bergen bolsańız, aldınǵı processte `androidshi #2`niń járdemi menen qáte tabılǵan edi, al bul jerde CI ózi taptı, adamnıń járdemisiz.
3. endi androidshi #1 qashan barlıq qátelerin tuwrılamaǵanınsha CI onı eskertip turaberedi. Bul degeni kod `androidshi #2`niń "qolına" jetkende kóplegen qáteler durıslanǵan boladı ham onıń kóp waqtı únemlenedi.
4. sonday-aq `tester`gede jeńillew boladı, sebebi qáteler azaydı hám endigiden bılay ol júkleniwshi fayldı ózi jaratıp otırıwı shárt emes, CI serverde hár bir buildtiki saqlanǵan boladi, tek júklep alsa boldı.

Bizlerdiń proektimizde Travis-CI degen open-source proektler ushın biypul CI sistemadan paydalandıq. Onıń sazlawları tuwrılanǵan hám islewge tayar turıptı. Endi baǵdarlamalastırıw processi tómendegishe boladı:
1. `git push` bolǵan waqıtta Travis'ke avtomat xabar jetip baradı
2. Travis aqırǵi kodtı githubtan kóshirip aladı, hám build qılıwdı baslaydı
3. Eger build tabıslı bolsa statikalıq analiz ásbapların iske qosadı
4. Onnan keyin eger bar bolsa testlerdi júkleydi
5. Eger joqarıdaǵı 2-4 qádemlerdiń arasında qálegen birewinde qáte shıqsa, build process sol waqıtta toqtatıladı, hám kod iyesine xabar jiberiledi, build sátsiz boldı dep

Ádette Travis'te build 4-5 minut ishinde pitiwi kerek, bul degeni siz push qılǵanıńızdan keyin 5-6 minutqa shekem xat kelmese, demek qosqan kodıńızda mashqala tabılmadı degeni.

Push qılıwdan aldın `gradlew check` komandasın paydalanǵanıńız jaqsı (bul hámme statikalıq analiz ásbapların iske qosadı), sonda eger qáte bar bolsa, onı Traviske jetip barmawınan aldın tabasız.

Proekttimiz Travis'te mına jerde jaylasqan, usı jerde build'lar tariyxın kórińizge boladı: https://travis-ci.org/shagalalab/sozlik-android