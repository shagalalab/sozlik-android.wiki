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
Bilemen, dım uzın metod bolıp ketti, biraq eger qosımsha kitapxanalardan paydalanılmasa, Java'nıń ózinde usınday kóp kod jazıw kerek tarmaq baylanısı ushın. Bul metod berilgen URL adreske POST túrindegi baylanıs jasaydı. 
