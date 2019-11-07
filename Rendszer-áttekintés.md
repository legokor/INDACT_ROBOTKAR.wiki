Két STM és egy PC.

A projekt és a rendszer felépítésének távlati célja.
Egy hengerkoordináta-rendszerben dolgozó robotkar készítése, kéz-szerű megfogóval. A robot két mikrokontroller segítségével működik, valamint egy PC-vel kommunikál. Mindkét mikrokontroller 1-1 STM vezérlő, típusuk és feladatok azonban különböző.


## Felépítés és alkatrészek:

**STM #1** ([STM32F429ZI] (https://www.st.com/en/microcontrollers-microprocessors/stm32f429zi.html):
Felel a motorok vezérléséért, a perifériák kezeléséért, kommunikál a másik STM-mel és a PC-vel. 
- 3 tengely vezérlése
- megfogó vezérlése
- interface kezelése
- végállás kapcsolók
- kommunikáció STM #2-vel
- kommunikáció PC-vel
- Z tengely enkóder olvasása

FreeRTOS alapú szoftver.

**STM #2** ([STM32F303RE](https://www.st.com/en/evaluation-tools/nucleo-f303re.html):
Felügyelő mikrokontroller, feladata a következők:
- hőmérséklet szenzor
- LCD kijelző
- kommunikáció STM #1-gyel
- ventillátor szabályzás

**PC**:
- LabView környezetben futó program
- kommunikáció STM #1-gyel
- interface STM #1-nek

**forgatómotor**: 
- megnevezés: MotorR1
- eszköz: [ZR20](https://www.isel.com/hu/zr20.html)
- vezérlő: [Microstep M542](http://www.leadshine.com/UploadFile/Down/M542d.pdf)

**függőleges** mozgásért felelős motor (ami a robot tetején van):
- megnevezés: MotorPVertical
- eszköz: [60HS67, NEMA23 type](https://www.cncpart.hu/elektronika/leptetomotor/leptetomotor232128)
- vezérlő: [Pico Drive](https://www.cncpart.hu/picodrive-leptetomotor-vezerlo)

**vízszintes** mozgásért felelős motor (ami a vízszintes tengelyen van):
- megnevezés: MotorPHorizontal
- eszköz: [60HS67, NEMA23 type](https://www.cncpart.hu/elektronika/leptetomotor/leptetomotor232128)
- vezérlő: [Pico Drive](https://www.cncpart.hu/picodrive-leptetomotor-vezerlo)


**Megfogó**:
- Emberi kézhez hasonló szerkezet. 5 ujjas, 3 szervomotorral vezérelve, külön-külön a nagyujj//mutató- és középsőujj//gyürüs- és kisujj
- 3D nyomtatással készített, szilárd kontaktos mozgatási mechanikával (értsd: nincs bowden sem rugó/gumi)