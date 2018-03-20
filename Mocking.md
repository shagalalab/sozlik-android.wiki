[Aldınǵı bólimde](https://github.com/shagalalab/sozlik-android/wiki/Unit-testing) baslaǵan `Person` mısalımızdı dawam etemiz. Házir biz `Person` obyektin lokal ortalıǵımızda jarata alamız. Aytayıq, bizge usı `Person` obyektin serverge jazıw tapsırması berildi. Sol ushın biz tómendegi `save` metodın qosamız:
```java
boolean save() {
    try {
        String url = "http://www.mocky.io/v2/5aa324543100004e0026e1e7";
        URL obj = new URL(url);
        HttpURLConnection con = (HttpURLConnection) obj.openConnection();

        //add request header
        con.setRequestMethod("POST");

        String urlParameters = "first_name=" + firstName + "&last_name=" + lastName;

        // Send post request
        con.setDoOutput(true);
        DataOutputStream wr = new DataOutputStream(con.getOutputStream());
        wr.writeBytes(urlParameters);
        wr.flush();
        wr.close();

        int responseCode = con.getResponseCode();

        BufferedReader in = new BufferedReader(new InputStreamReader(con.getInputStream()));
        String inputLine;
        StringBuilder response = new StringBuilder();

        while ((inputLine = in.readLine()) != null) {
            response.append(inputLine);
        }
        in.close();
        
        return responseCode == 200 && response.toString().contains("success");
    } catch (Exception e) {
        e.printStackTrace();
        return false;
    }
}
```
Bilemen, dım uzın metod bolıp ketti, biraq eger qosımsha kitapxanalardan paydalanılmasa, Java'nıń ózinde usınday kóp kod jazıw kerek tarmaq baylanısı ushın. Bul metod berilgen URL adreske POST túrindegi baylanıs jasaydı. Bul metod `boolean` qaytaradı, eger Person obyektimizdi tabıslı saqlay alsaq `true`, keri jaǵdayda `false`.

Endi usı metodqa unit test jazıw haqqında oylap kóreyik, yaǵnıy test jazıw processinde qanday mashqalalarǵa tuwrı keliwimiz múmkin. 

Birinshi kózge túsetuǵın nárse, tarmaq penen islesetuǵın háreketler biraz waqıt aladı, bul bolsa unit testler tez bolıwı kerek degen qaǵıydaǵa qarsı keledi. Bálkim siz aytıwıńız múmkin, tarmaqqa soraw jiberip juwabın alıwǵa asıp ketse 2-3 sekund ketpeyme, bul uzaq waqıt emesqo dep. Eger siziń baǵdarlamańızda tek ǵana usı jalǵız bir test bar bolsa, onda durıs, biraq ádette proekttiń quramalalılıǵına qarap, júzlegen testler jazılǵan bolıwı múmkin. Bul waqıtta hár bir 2-3 sekund úlken rol oynaydı, sebebi soǵan qarap test ya tez ya áste júkleniwi múmkin.

Ekinshi mashqala, bul jerde `Single Responsibility` principi buzılıp atır. Nege deseńiz `Person` klassınıń wazıypası tek adam obyektin jaratıw, yaǵnıy onıń atı, familiyası, jası hám soǵan usaǵan maǵlıwmatlardı jıynap saqlaw. Bul obyektti tarmaq arqalı serverge saqlaw ushın basqa obyekt juwapker bolıwı kerek, sebebi tarmaq penen islesiw bul ulıwma basqa tema, ol bul jerde `Person` klassınıń juwapkershiligi bolmawı kerek.

Usı mashqalalardı esapqa alıp, biz `Person` klassındaǵı tarmaq penen isleytuǵın funkciyasın bólek klassqa alıp shıǵamız hám ol tómendegidey kóriniske iye boladı:
```java
import java.io.BufferedReader;
import java.io.DataOutputStream;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;
import java.util.HashMap;

class NetworkClient {
    
    HashMap<Integer, String> sendPostRequest(String url, String urlParameters) {
        HashMap<Integer, String> result = new HashMap<>();
        try {
            URL obj = new URL(url);
            HttpURLConnection con = (HttpURLConnection) obj.openConnection();
            con.setRequestMethod("POST");
            con.setDoOutput(true);
            
            DataOutputStream wr = new DataOutputStream(con.getOutputStream());
            wr.writeBytes(urlParameters);
            wr.flush();
            wr.close();
            
            BufferedReader in = new BufferedReader(new InputStreamReader(con.getInputStream()));
            String inputLine;
            StringBuilder response = new StringBuilder();
            
            while ((inputLine = in.readLine()) != null) {
                response.append(inputLine);
            }
            in.close();
            result.put(con.getResponseCode(), response.toString());
            return result;
        } catch (Exception e) {
            e.printStackTrace();
            return result;
        }
    }
}
```

Endi `Person` klassınıń `save()` metodı tómendegi kóriniske iye boladı:
```java
boolean save() {
    String url = "http://www.mocky.io/v2/5aa324543100004e0026e1e7";
    String parameters = "first_name=" + firstName + "&last_name=" + lastName;
    
    NetworkClient client = new NetworkClient();
    HashMap<Integer, String> result = client.sendPostRequest(url, parameters);
    int responseCode = (int) result.keySet().toArray()[0];
    return responseCode == 200 && result.get(responseCode).contains("success");
}
```
Endi aldınǵıǵa salıstırǵanda ádewir jaqsılandı, tarmaq penen islewshi metod bólek klassqa kóshirildi hám endigiden bılay `Person` klassı tarmaq penen baylanıs jasaw wazıypasınan qutıldı! 

Joqarıda aytılǵan `Single Responsibility` principine bul klassımız endi juwap beredi, biraq `save` metodın test qılamız desek ele uzaq waqıt aladı, sebebi tarmaq penen baylanısqa waqıt ketedi. Bılayınsha alıp qarasaq, bizler `Person` klassında tarmaq penen baylanıstı tekseriwimiz kerek emes, sebebi tarmaq penen islesiw ushın bólek klass jazılǵan hám kerek bolsa sol klasstıń ózine testler jazılıwı kerek. Bul klassta bizler tarmaq penen islewshi klass kútilgendey islewi kerek dep qabıl qılıwımız kerek, onıń durıs islemewi `Person` klassınıń ayıbı emes, al sol tarmaq penen islewshi klasstıń ayıbı boladı.

Endigi soraw, sol tarmaq penen islewshi klasstıń eki túrli variantı bolsa qalay bolar edi, birinshisi, haqıyqıy, ırastanda tarmaq penen baylanısadı, al ekinshisi tek test ushın paydalanıladı. Test variantı tez isleytuǵın qılamız, ol tarmaq penen baylanıspaydı, tek sonı simulyaciya qıladı. Bul nárse aldınnan belgili mashqala hám onı baǵdarlamalastırıw dúnyasında tabıslı sheshilgen desek aljaspaymız.

`Dependency injection (DI)` principi bul jerde bizge járdem beredi. Bul principke qısqa táriyp beretuǵın bolsaq, ol klasslarǵa kerekli bolǵan obyektlerdi sırttan beriwdı úgitleydi, máselen klass konstruktor arqalı (konstruktor arqalı ilajı bolmasa onda bólek metod arqalıda boladı). Bizlerdiń mısalımızda, `save` metodında `NetworkClient` obyektin metodtıń ózinde jaratılıp atır. Bul `DI` boyınsha durıs emes, sebebi bul jerde `Person` klassı `NetworkClient` klassına ǵárezli bolıp qalıp atır. Onıń ornına biz bul obyektti jaratıp, tayar túrinde konstruktor arqalı bergenimiz maqul. Sonda biziń Person klassımız tómendegi kóriniske iye boladı:
```java
class Person {
    private String firstName;
    private String lastName;
    private NetworkClient client;
    
    Person(String firstName, String lastName, NetworkClient client) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.client = client;
    }
    
    String getDisplayName() {
        return firstName + " " + lastName;
    }
    
    boolean save(String url, String parameters) {
        HashMap<Integer, String> result = client.sendPostRequest(url, parameters);
        int responseCode = (int) result.keySet().toArray()[0];
        return responseCode == 200 && result.get(responseCode).contains("success");
    }
}
```

Endi ádewir jaqsılandı, `NetworkClient` konstruktor arqalı beriledi, yaǵnıy klasstıń islewi ushın kerekli bolǵan barlıq obyektler "sırttan" berilmekte. Biraq elege shekem biz `NetworkClient`tiń aniq bir implementaciyasına qaramlı bolıp atırmız. Keleshekte tarmaq penen islewshi klassımız ózgeretuǵın bolsa, onda oǵan qaramlı klasslardıń barlıǵı ózgeriwi kerek boladı, al bul bolsa qálemegen hádiyse. Sonıń ushın ilajı barınsha biz `NetworkClient`ti ulıwmalastırıwımız kerek boladı. Javada bul maqset ushın `interface`ler bar, interfeys bul kontrakt yamasa kelisim rolin atqaradı. Yaǵnıy, bir interfeys jaratamız hám sol interfeyste kórsetilgen shártlerdi bejeremen degen klass onı `implement` qıladı. Sol ushın biz bólek interfeys jaratamız hám onı `NetworkInterface` dep qoyayıq:
```java
interface NetworkInterface {
    HashMap<Integer, String> sendPostRequest(String url, String parameters);
}
```
Endi biziń `NetworkClient`imizdi usı interfeystiń kontraktın bejeretuǵın qılamız, sonda tómendegishe variantqa ózgeredi:
```java
class NetworkClient implements NetworkInterface {
    
    @Override
    public HashMap<Integer, String> sendPostRequest(String url, String parameters) {
        ... // metodtıń ishki kórinisi ózgermedi
    }
}
```
Bul jerde ózgerislerden `implements NetworkInterface` hám `@Override` annotaciyası qosıldı. Bir qarastan bul ápiwayı ózgeris, biraq ádewir qolaylıqlarǵa alıp keledi. Endi bizlerdiń `NetworkClient`ımız `NetworkInterface`ti "implement" qılǵanı ushın, `Person` klassın tómendegishe ózgertiwge boladı:
```java
class Person {
    private String firstName;
    private String lastName;
    private NetworkInterface client;
    
    Person(String firstName, String lastName, NetworkInterface client) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.client = client;
    }

    ... // basqa metodlar ózgerissiz
}
```
Bul jerde biz `NetworkClient`ti `NetworkInterface`ke ózgerttik. Bul bizlerge tómendegi múmkinshiliklerdi beredi:
1. Keleshekte `NetworkClient` ózgeretuǵın bolıp qalsa (máselen tezlew isleytuǵın kitapxana shıǵıp, soǵan ótiwge qarar qılınsa), ol biziń `Person` klassımızǵa tásir etpeydi, sebebi `NetworkInterface`ti implement qılatuǵın qálegen klasstı bersek boladı konstruktorǵa. 
2. Test ushın hám úlken payda, endi test ushın `NetworkInterface`ti implement qılatuǵın bólek klass jaratıp alsaq boladı, máselen mınanday:
```java
public class TestNetworkClient implements NetworkInterface {
    
    @Override
    public HashMap<Integer, String> sendPostRequest(String url, String urlParameters) {
        HashMap<Integer, String> result = new HashMap<>(1);
        result.put(200, "success");
        return result;
    }
}
```
Bul jerde biz tek kútilgen juwaptı qaytarıp atırmız. Test waqtında konstruktorǵa `TestNetworkClient` obyektin beremiz, sonıń menen test waqtında tez juwaptı ala alamız, tarmaq baylanıs jasamay-aq. Sonda testimiz tómendegi kóriniske iye boladı:
```java
@Test
public void testSaveSuccess() {
    Person person = new Person("User", "Passwordovich", new TestNetworkClient());
    boolean result = person.save("someUrl", "someParams");
    assertTrue(result);
}
```

Test ushın bólek klass jaratıw jaqsı, biraq hár bir test qılınatuǵın klass ushın bólek klass jaratıp otırıw kóp waqıttı talap etedi hám olardıń barlıǵın keleshekte qollaw qıyın bolıwı múmkin. Sonıń ushın `unit testing`de `mocking` degen túsinik bar hám ol usınday jaǵdaylardı jeńilletiw ushın mólsherlengen.

Ápiwayı til menen aytqanda, `mock` qılıw degenimiz bul bir obyekttiń is-háreketlerin simulyaciya qılıw. Ádette bul unit testlerde ǵárezli obyektlerdiń háreketlerin simulyaciya qılıwda keń qollanıladı. Java'da `mock`lar menen islew ushın keń tarqalǵan [Mockito](http://site.mockito.org/) degen kitapxana bar, bizde test ushın onnan paydalanamız.

Mısal retinde joqarıdaǵı `Person` klassımızdıń testlerine `mock`lardı qollap baslayıq. 
```java
import org.junit.Before;
import org.junit.Test;

import static org.junit.Assert.*;
import static org.mockito.Mockito.mock;

public class PersonTest {
    private NetworkInterface networkClientMock;
    private HashMap<Integer, String> networkResult = new HashMap<>(1);
    private Person person;
    
    @Before
    public void setUp() throws Exception {
        networkClientMock = mock(NetworkInterface.class);
        person = new Person("User", "Passwordovich", networkClientMock);
    }
    
    @Test
    public void testPersonName() {
        assertEquals("User Passwordovich", person.getDisplayName());
        assertNotEquals("Admin Qwertyevich", person.getDisplayName());
    }
    
    //...
    
}
```
JUnit'te `Before` degen annotaciya bar, ol hár bir test metodı bejeriliwinen aldın shaqırıladı. `Before`da ádette testler ushın kerek bolǵan obyektler jaratıladı. Joqarıda mısalımızda, `testPersonName` metodınıń islewi ushın `Person` obyekti jaratılǵan bolıwı kerek hám onı `@Before` menen belgilengen metodta jaratamız (bul jerde metod atı rol oynamaydı, qálegen atama bolıwı múmkin, sebebi kompilyator onı annotaciya boyınsha izlep tabadı). 

Endi birinshi `mock` obyektimizdi jaratsaq. `setUp()` metodına itibar bergen bolsańız, `networkClientMock` ózgeriwshisin `mock` obyekt qılıp jaratıp atırmız. Onıń ushın `Mockito` kitapxanasındaǵı `mock` metodın shaqıramız hám oǵan klass túrin jiberemiz. Sol berilgen klass túrine qarap `mock` obyekti jaratıladı.

