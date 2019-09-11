Két STM és egy PC.

A projekt és a rendszer felépítésének távlati célja.
Egy hengerkoordináta-rendszerben dolgozó robotkar készítése, kéz-szerű megfogóval. A robot két mikrokontroller segítségével működik, valamint egy PC-evl kommunikál. Mindkét mikrokontroller 1-1 STM vezérlő, típusuk és feladatok azonban különböző.

STM #1 (STM32F429ZI - https://www.st.com/en/microcontrollers-microprocessors/stm32f429zi.html):
Felel a motorok vezérléséért, a perifériák kezeléséért, kommunikál a másik STM-mel és a PC-vel. 
- 3 tengely vezérlése
- megfogó vezérlése
- interface kezelése
- végállás kapcsolók
- kommunikáció STM #2-vel
- kommunikáció PC-vel
- Z tengely enkóder olvasása

FreeRTOS alapú szoftver.

STM #2 (STM32F303RE - https://www.st.com/en/evaluation-tools/nucleo-f303re.html):
Felügyelő mikrokontroller, feladata a következők:
- hőmérséklet szenzor
- LCD kijelző
- kommunikáció STM #1-gyel
- ventillátor szabályzás

PC:
- LabView környezetben futó program
- kommunikáció STM #1-gyel
- interface STM #1-nek

Felépítés és alkatrészek:
