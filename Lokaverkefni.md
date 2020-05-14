_1.	Skoðaðu Vélbúnaður og blink: Ladyada´s lesson 0, 1 og 2 og svaraðu eftirfarandi spurningum: (4%)_
_i.	Hvað er þetta á Arduino og hlutverk þess (sjá mynd)?_ Þetta er onboard power supply, 5V. Sem breytir 7-20V í 5V.  
ii.	Að hvaða leyti er gagnapinni 13 sérstakur í Arduino Uno? L LED-ið tengist í pinna 13. Það er LED-ið  sem ég get stjórnað og það er til að kveikja og slökkva þegar ég ætla að fara að skrifa kóða.
iii.	Hver er munurinn á digtial og analog input pinnum? Digital stjórnar blikki, relay og LED en analog getur skynjað. Digital pinnar bæði gefa og móttaka merki en Analog (stillanlegir), bara móttaka.  Digital getur bara veirð HIGH og LOW en analog hvaða tala sem er.
iv.	Hjá sumum digital pinnum er tilda merki (~) fyrir PWM. Hvað er e. Pulse Width Modulation (PWM) og fyrir hvað er það notað? Það er púlsbreiddarmótun og snýst um að stýra púlstímanum sem hlutfalli af lotutímanum og þetta hefur því áhrif á Duty Cycle.
2.	Pushbutton (Digital Input) í TinkerCad Projects (4%)
i.	Hverju myndi það breyta ef við myndum tengja viðnám fyrir hnappinn í 5V í staðinn fyrir jörð (GND)? Þá springur peran
ii.	Afhverju þarf pinni 2 að vera tengdur við jörð? Pinni 2 er tengdur í gegnum 10K resistor við jörð. Ef ég ýti á takkann, þá tengjast þræðirnir í rofanum og þá tengist pinni 2 við 5V án resistor. Hann mun ekki jarðtengjast af því að hún er bara 10K. Annars myndi pinni 2 ekki tengjast neinu fyrr en það er ýtt á takkann.
iii.	Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.
3.	Potentiometer (Analog Input) í TinkerCad Projects (4%)
i.	Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með? ADC tekur analog mælingar á spennu og skilar út digital mælingum
ii.	Hvað gerist ef við tengjum digital skynjara við analog pinna?
4.	Using the Serial Monitor í TinkerCad Projects (4%)
i.	Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu? BAUD er bits á sek. Og þetta er skipun um hversu hratt þetta á að virka.
5.	Photoresistor (Analog Input) í TinkerCad Projects (4%)
i.	Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
analogWrite(9, map(sensorValue, 0, 1023, 0, 255));
0 er slökkt, 255 er full birta, 9 er pinnanúmerið 0,1023 er útreikningur á straumi.
6.	Ultrasonic Distance Sensor í TinkerCad Projects (5%)
i.	Breyttu kóðanum þannig að hann vinnur eingöngu með sentimetra.
https://www.tinkercad.com/things/5S8livcUgRM-copy-of-grand-sango-albar/editel?tenant=circuits
ii.	Hvað gerir timeout í eftirfarandi falli? pulseIn(pin, value, timeout);
7.	Project 6: Light Theremin (hátalari og ljósviðnám) í TinkerCad Projects (5%)
i.	Hvað er verkhlutfall (e. duty cycle) og hvernig tengist það tíðni (e. frequency)? Það er hlutfallið á milli púlstímans og alls lotutímans og segir til um hversu mikinn hluta lotutímans púlsinn skilar afköstum. Er mælt í prósentum. 
ii.	Tíðni (e. frequnzy) er mæld í Hertz (Hz). Útskýrðu hvernig það er gert. Tíðni er fjöldi riða (bylgjur) á sekúndu. Því fleiri sem riðin eru þeim mun hærri er tíðnin. Núll -jákvætt hámar-núll-neikvætt hámark-núll = eitt rið (bylgja).
