# SARRERA
Covid-19aren aurrean bizitzen ari garen situazioa errexteko, 20 minuturo 5 minutu leihoak irekitzeko IoT sistema bat eratuko dugu. Honen helburua CO2 sentsore batekin airean dagoen hainbat datu jasoko dira eta datu hauei esker, jakingo dugu noiz ireki edo itsi ditzazkegun leihoak. Bestalde, datu guztiak Raspberry-Pi batera bidali eta honek Alexa gailuarekin (NodeRed erabilita) leihoetan eta CO2 sentsorea bertatik konfiguratzeko aukera izango dugu. Jarraian, proiektuaren krokix bat gehituko da.

# ERABILI DEN MATERIALA
## ESP32 Beetle x(2) 
Beetle-a leihoko sentsoreen burbuina izango da. Ortaz aparte NodeRed-ekin mezularia izango da.
<p align="center">
  <img width="300" height="250" src="https://images-na.ssl-images-amazon.com/images/I/61%2BqvvB9jmL._AC_SX522_.jpg">
</p>

## ESP8266 NodeMCU
Kasu honetan NodeMCU-a gure CO2 sentsoreak kontrolatuko du eta Beetle-a bezala NodeRed-ekin konektatu egingo da sentsoreak ematen dituen seinaleak idurikatzeko.
<p align="center">
  <img width="460" height="300" src="https://electronilab.co/wp-content/uploads/2016/02/NodeMCU-%E2%80%93-Board-de-desarrollo-con-m%C3%B3dulo-ESP8266-WiFi-y-Lua-1.jpg">
</p>

## Litio bateria(2)
Bateriak gure Beetleak elikatzeko erabiliko ditugu, horrela sentsoreak nahi dugun tokian ezarri izan dezakegun.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSknJpL85TrrIiIRkXitM55FZY-IamVMxsvAA&usqp=CAU)

## Magnetic Reed x(2)
Magnetic Reed-ak leihoa irekita edo itxita dagoen jakiteko erabiliko ditugu. Switch hauek oso bereziak dira, sentsore magnetikoak dira, hau da, soilik kanpo magnetiko bat detektatzean, beraien egoera aldatzen da. Honei eta imanei esker jakinarazi dezakegu leihoa irekita edo itxita dagoen. 
![](https://robu.in/wp-content/uploads/2017/09/y213-magnetic-reed-switch-2-14mm-open-nadieleczone-1701-04-nadieleczone@2.jpg)

## Airearen kalitatea sentsorea(Metriful MS430)
Metriful sentsorea CO2 sentsore bezala lan egingo du. Berez ez dauka CO2 sentsore bat baina dauzkan sentsorei esker hanbit kalkulo egin ondoren CO2 kantitatearen aproximazio bat lortu dezake.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSwblSzBO-Mvk6_2urAxk1zS9GUyYxrpQ1_Eg&usqp=CAU)

## Iman txikiak x(2).
Imanak leihoetan ezarriko dira Magnetic Reed-a aktibatzeko.
<p align="center">
  <img width="460" height="300" src="https://cdn-tienda.bricogeek.com/615-thickbox_default/iman-de-neodimio-cubo.jpg">
</p>

## Raspberry
Raspberry Pi 1, 2, 3 eta 3+ modeloetan oinarrituta. Nodo Zentrala izango da.

<p align="center">
  <img width="460" height="300" src="https://cdn-tienda.bricogeek.com/5860-thickbox_default/raspberry-pi-4-model-b-4-gb.jpg">
</p>

# PROIEKTUAREN LABURPENA




