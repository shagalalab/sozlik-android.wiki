Baǵdarlamalastırıwda, tilekke qarsı, kópshilik test jazıwǵa onsha itibar bermeydi. Test jazıw baǵdarlamanıń durıs hám isenimli islewi ushın úlken járdem bolıwı múmkin, sebebi testler jazılǵan kodtıń durıs islep turǵanın tastıyqlawǵa járdem beredi. Shártli túrde, testlerdi eki toparǵa bólsek boladı:

* **Unit testler** - bul ádette baǵdarlamanıń biznes logikasın tekseriw ushın qollanıladı, ádette bul bólim paydalanıwshılar ushın kórinbeydi, yaǵnıy baǵdarlamanıń ishinde jaylasqan boladı
* **User interface (UI) testleri** - bul baǵdarlamanıń sırtqı kórinisin, yaǵnıy paydalanıwshı menen islesetuǵın bólimi sınaladı, máselen web yaki mobil baǵdarlamalarda bir knopkanı yaki súwretti basqanda durıs betti ashıwı.

Bul maqalada bizler `unit testing`di kórip shıǵamız. Birinshi náwbette `unit testing` ózi ne degen soraw tuwıladı. `Unit test`ti inglis tilinen `birlik yaki modulli test` dep awdarsaq boladı hám onıń maqseti baǵdarlamanıń bir bólegin alıp, ońı bólek ortalıqta sınaqtan ótkiziw. Bul sınaq túrinen paydalanıw ushın baǵdarlama hár qaysısı bólek wazıypaǵa juwap beretuǵın modullerge tiykarlanǵan arxitektura boyınsha qurılǵan bolıwı kerek. Máselen, tómengdegi ápiwayı bir Person klassın alayıq:

```java
class Person {
    private String firstName;
    private String lastName;
    
    Person(String firstName, String lastName) {
        this.firstName = firstName;
        this.lastName = lastName;
    }
    
    String getDisplayName() {
        return firstName + " " + lastName;
    }
}
```
Bul klass adam obyektin jaratadı hám biz onı jaratqanımızda atı familiyasın beremiz. Usı klassqa `unit test` jazıp  kóreyik. 

```java
import org.junit.Test;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotEquals;

public class PersonTest {
    
    @Test
    public void testPersonName() {
        Person person = new Person("User", "Passwordovich");
        
        assertEquals("User Passwordovich", person.getDisplayName());
        assertNotEquals("Admin Qwertyevich", person.getDisplayName());
    }
    
}
```
Itibar bergen bolsańız test qılınıp atırǵan klasstıń izine `Test` sózi qosılǵan, biraq testti bejeriw ushın bul májbúriy qaǵıyda emes, qosapaǵan jaǵdayda da isleyberedi. Ádette, qolaylıq esabında, berilgen klass ushın testti ańsat tabıwǵa izine `Test` qosıladı.

Bul `PersonTest` klassı ápiwayı java klass esaplanadı, yaǵnıy basqa klasslardan derlik ayırmashılıǵı joq. `Person` klassında `getDisplayName` metodı bar, bul metod bizge adamnıń atı familiyasın qaytaradı. Usı metodtı sınaqtan ótkeriw ushın `testPersonName` metodı qosılǵan. Bul jerde basqa metodlardan jalǵız ayırmashılıq bul `@Test` annotaciyasınıń barlıǵı. Yaǵnıy, usı annotaciya arqalı sistema bul klass ápiwayı klass emes, al unit test ushın jazılǵan klass ekenin anıqlaydı. Bul degeni eger qálegen klasstıń ishinde `@Test` annotaciyası qosılsa, onda sistema onı test klassı dep esaplaydı.

`testPersonName` metodınıń islewine kelsek, basta `Person` klassınıń obyektin jaratamız. Onnan keyin `assertEquals` hám `assertNotEquals` metodları arqalı nátiyjelerdi tekseremiz. `assertEquals` metodına eki parametr qabıl etedi hám ol ekewinińde teń ekenligin tekseredi. Eger ekewi bir bolsa, sınaqtan ótken esaplanadı hám dawam eteberedi, eger teń bolmasa onda test sol jerde toqtatılıp, qáte kórsetiledi. `assertNotEquals` bolsa `assertEquals`tiń qarama-qarsısı esaplanadı, yaǵnıy eki berilgen obyekt teń emesligin tekseredi. Itibar bergen bolsańız, `assertEquals` metodı arqali biz `Person` klassındaǵı `getDisplayName` metodınıń durıs islep turǵanın teksermektemiz. `assertEquals`tiń birinshi parametri esabında biz kútken nátiyjeni beremiz, yaǵnıy biz `getDisplayName` metodı bizge "User Passwordovich" degen juwap qaytarıwın kútpektemiz, al ekinshi parametr esabında real metodtıń qaytarıp atırǵan juwabı. `assertNotEquals` bul jerde mısal retinde qosıp kettik, onıń islew principleri hám parametrleri `assertEquals` penen birdey, tek bir ózgeshiligi teń emesligin tekseredi.

Eger joqarıdaǵı qatardı `assertEquals("User, Passwordovich", person.getDisplayName());` dep ózgertkenimizde, tómendegi qáte shıǵadı:
```
org.junit.ComparisonFailure: 
Expected :User, Passwordovich
Actual   :User Passwordovich
```
Artıqsha komentariy bul jerde shárt emes shıǵar.

`assertEquals` penen `assertNotEquals` bul `assert` penen baslanatuǵın metodlardıń tek eki variantı, onnan basqa hár qıylı situaciyalardı esapqa alǵan halda, JUnit baǵdaralamashıları tómendegi metodlardıda qosqan:
* `assertArrayEquals`, massivlerdi salıstıradı
* `assertTrue`, bul `assertEquals(true, realValue)` menen bir, yaǵnıy tek `assertTrue(realValue)` deymiz
* `assertFalse`, `assertTrue` menen bir islew principi
* `assertSame`, `assertEquals`qa usas, biraq salıstırılıp atırǵan eki obyekt bir ekenin tekseredi, yaǵnıy yadta (memory) ekewide birdey obyektke múráját etip atırǵanın tekseredi
* `assertNotSame`, `assertSame`ge usas
* `assertNull`, bul `assertEquals(null, realValue)` menen bir
* `assertNotNull`, `assertNull`ge usas

Ulıwma alǵanda unit testtiń maqseti hár bir metod kútilgenindey islep turǵanın tekseriw. Unit testten paydalana alıw ushın metod hám klass `Single Responsibility` principine tiykarlanǵan bolıwı kerek. 