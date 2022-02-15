Knihovna Thermal_Printer neobsahuje žádnou C++ třídu, ale je strukturovaná jako množina céčkových funkcí. Hlavním cílem je zjednodušit tisk textu a grafiky na levných termo tiskárnách. Základní kroky při používání jsou:
* Vyhledání (Scan) podporovaná BLE tiskárny (odpovídající jménu podporované tiskárny)
* Připojení se (Connect) k podporované tiskárně
* Tisk textu nebo grafiky
* Odpojení se (Disconnect)

Prohlédněte si prosím příklady pro snazší pochopení jednotlivých kroků. Zde jsou vystavené funkce:

`int tpScan(void)`  
Zahájí BLE vyhledávání (scan) podporovaných zařízení po dobu 5 sekund. Tato funkce je úspěšná pouze pokud najde tiskárnu se jménem na seznamu podporovaných tiskáren (například MTP-2). Můžete mít tiskárnu, která je podporovaná, ale prezentuje se nerospoznaným BLE jménem. V takovém případě použijte druhou funkci tpScan, která vám umožní zadat jméno.  
Vrací true, pokud nalezne tiskárnu; false, pokud žádnou tiskárnu nenalezne.

`int tpScan(char *szName, int iSeconds)`  
Zahájí BLE vyhledávání (scan) vyjmenovaného zařízení po dobu `iSeconds`.  
Vrací true, pokud nalezne tiskárnu; false, pokud žádnou tiskárnu nenalezne.

`int tpConnect(void)`  
Po úspěšném vyhledávání, toto zahájí BLE připojení k tiskárně. Když je připojeno, ostatní počítače nemohou spolupracovat s tiskárnou. Informace získané během prohledávání (BLE MAC adresa) jsou uchovány interně a mohou být použity k opakovanému připojení / odpojení ke stejné tiskárně pokud je potřeba, než je provedeno další vyhledávání.  
Vrací true, pokud je úspěšný; false, pokud se nelze spojit.

`void tpDisconnect(void)`  
Ukončí aktuální BLE spojení. Pokud není připojeno, je tento příkaz ignorován.

`int tpIsConnected(void)`  
Vrací true, pokud je aktuálně připojeno k tiskárně; false, pokud není.

`void tpSetWriteMode(uint8_t bWriteMode)`  
Data přenášená pomocí Bluetooth Low Energy mohou být odesílána s čekáním na potvrzení přijetí (withResponse), nebo bez čekání (withoutResponse). Rozdíl je v tom, že přenos s potvrzováním trvá mnohem déle, protože odesílatel musí čekat na potvrzení každého odeslaného paketu. Některé tiskárny umožňují zpracovávat data tak rychle, jak jsou odesílána a některé ne. Výchozí hodnota je zápis "withResponse". Můžete zadat hodnoty MODE_WITH_RESPONSE nebo MODE_WITHOUT_RESPONSE pro ovládání tohoto chování.

`void tpSetBackBuffer(uint8_t *pBuffer, int iWidth, int iHeight)`  
Pro vytváření a tisk grafiky, je nutné, definovat prostor v RAM, kde se bude ukládat obrázek před jeho odesláním do tiskárny. Jelikož tiskárna používá 1 bit na pixel, množství paměti není příliš veliké. Tiskárny se šířkou 57 mm mají maximální šířku 384 pixelů, tiskárny se šířkou 80 mm mají maximálně 576 pixelů. Ty se převedou na 48, respektive 72 bajtů. Práce se čtvercovým obrázkem 384x384 pixelů vyžaduje 48x384 = 18432 bajtů RAM. Použijte tuto funkci, aby jste předali buffer, který jste alokovali, aby jste umožnili tisk grafiky. Jelikož poskytujete ukazatel, můžete alokovat tento buffer jak staticky, tak dynamicky. Z pohledu použití knihovny není potřebné vědět tyto informace, ale pokud potřebujete přímý přístup k pixelu. Interně jsou uložené horizontálně s nejvýznamnějším bitem (MSB - 0x80) vlevo. Například, pokud máme pixely (0,0),(1,0) a (4,0) (3 pixely na řádce 0) jsou nastaveny, hodnota bajtu na pozici 0 bude 0xC8.

`void tpSetFont(int iFont, int iUnderline, int iDoubleWide, int iDoubleTall, int iEmphasized)`  
Pro tiskárny, které podporují tisk ASCII textu, tímto příkazem můžete nastavit velikost textu a jeho atributy. iFont může být buď FONT_12x24 nebo FONT_9x17.

`void tpQRCode(char *string)`  
Tisk dvourozměrného (QR) kódu ze zadaného (nulou ukončeného) řetězce. Ne všechny tiskárny podporují tisk čárových kódů. Zarovnávání textu ovlivňuje polohu kódu na papíře.

`void tp1DBarcode(int iType, int iHeight, char *szData, int iTextPos)`  
Tisk jednorozměrného čárového kódu. Ne všechny tiskárny podporují tisk čárových kódů, a ty které jej podporují nemusí podporovat všechny typy. Čitelný text obsahu čárového kódu může být vytištěn pod kód, nad kód, obojí, nebo vůbec. Ne všechny tiskárny podporují všechny možnosti. Parametr `iType` specifikuje typ čárového kódu. Může se jednat o tyto typy:  
BARCODE_UPCA  
BARCODE_UPCE  
BARCODE_EAN13  
BARCODE_EAN8  
BARCODE_CODE39  
BARCODE_ITF  
BARCODE_CODABAR  
BARCODE_CODE93  
BARCODE_CODE128  
BARCODE_GS1_128  
BARCODE_GS1_DATABAR_OMNI  
BARCODE_GS1_DATABAR_TRUNCATED  
BARCODE_GS1_DATABAR_LIMITED  
BARCODE_GS1_DATABAR_EXPANDED  
BARCODE_CODE128_AUTO  

Výška `iHeight` je počet pixelů, které má kód na výšku. `szData` ukazuje na nulou zakončený ASCII řetězec, obsahující data k vytištění a nakonec iTextPos může být: BARCODE_TEXT_NONE, BARCODE_TEXT_ABOVE, BARCODE_TEXT_BELOW, BARCODE_TEXT_BOTH.

`void tpAlign(uint8_t ucAlignment)`  
Nastavuje zarovnávání textu. Platné hodnoty jsou ALIGN_LEFT, ALIGN_CENTER, a ALIGN_RIGHT. Zarovnávání je podporováno pouze tiskárnami, které podporují tisk textu a čárových kódů (což například kočička není).

`void tpFeed(int iLines)`  
Vysunutí papíru dopředu o 1 až 255 řádek (řádek jednoho pixelu grafiky). Výchozí vysunutí jedné normální řádky je 1/6 palce, což je 28 pixelů.
Kočičková tiskárna podporuje také záporné hodnoty (-1 až -255). Pro záporné hodnoty je papír zasunut zpět do tiskárny a je možné na jedno místo tisknout dvakrát.

`int tpGetWidth(void)`  
Vrací maximální šířku tisku připojené tiskárny v pixelech. Pokud není připojená žádná tiskárna, vrací 0. Doposud známé hodnoty jsou 384 (pro tiskárny s papírem 57 mm) a 576 (pro tiskárny s papírem 80 mm).

`int tpPrint(char *pString)`  
Odešle nulou zakončený C-string do aktuálně připojené tiskárny, která podporuje ASCII tisk. Pokud délka řetězce nepřekročí jednu řádku a neobsahuje znak pro návrat vozíku (/n), zůstane řetězec čekat v interním bufferu tiskárny, dokud se tiskárna nepotřebuje posunout na další řádek. Protože tiskárna tiskne každou mikrořádku najednou, nemůže vytisknout nedokončenou řádku a čekat na její dokončení.  
Kočičková tiskárna používá tabulku znaků v programu. Výchozí znaková sada je ANSI 437, ale při překladu lze použít přepínač CP852_SUPPORT, který umožní používat znakovou sadu CP 852 (Latin-2). Font má velikost 8×8 bodů.

`int tpPrintLine(char *pString)`  
Stejně jako tpPrint(), jen navíc přidá znak pro návrat vozíku. Takže je řádka rovnou vytištěná a tisk přechází na další řádku.

`int tpPrintCustomText(GFXfont *pFont, int x, char *szMsg)`  
Tato funkce vytiskne jeden řádek textu (C-string) s použitím vlastního fontu ve formátu Adafruit_GFX a zakončí řádku. Hodnota `x` určuje první pixel sloupce začátku textu. Všechny pixely, které přesahují šířku tisku jsou oříznuty.

`void tpGetStringBox(GFXfont *pFont, char *szMsg, int *width, int *top, int *bottom)`  
Vrací ohraničující obdélník kolem C-stringu tištěného zadaným fontem. Používejte tuto šířku pro zjištění, jak velký je váš řetězec před použitím `tpPrintCustomText()`. Hodnoty `top` a `bottom` mohou být (a obvykle jsou) záporná čísla, protože se vztahují k prostoru nad 'základní řádkou' pro znaky.

`int tpDrawCustomText(GFXfont *pFont, int x, int y, char *szMsg)`  
Podobně jako `tpPrintCustomText()`. Tato funkce nakreslí text zadaným fontem do grafického bufferu definovaného předem pomocí `tpSetBackBuffer()`. 
Souřadnice `x`,`y` znamenají výchozí pozici základního řádku textu. Nezapomeňte, že text je většinou nad touto základní řádkou. Například napsat něco na souřadnice 0,0 znamená, že nebude nic vidět, protože text je nad řádkou 0.

`int tpDrawText(int x, int y, char *pString, int iFontSize, int bInvert)`  
Namaluje text s použitím jednoho vestavěných fontů do grafického bufferu s počátkem na zadaných souřadnicích `x, y`, které představují levý horní roh hraničního obdélníku. Znaky mají konstantní velikost. Font může být FONT_SMALL (8x8) nebo FONT_LARGE (16x24).

`int tpLoadBMP(uint8_t *pBMP, int bInvert, int iXOffset, int iYOffset)`  
Nahraje Windows bitmapu BMP (1-bit na pixel) na zadané souřadnice `iXOffset`, `iYOffset`. Zadaný ukazatel by měl ukazovat na začátek dat BMP souboru (BMPHEADER). Parametr `bInvert` umožňuje invertovat pixely černobílého obrázku.

`void tpFill(unsigned char ucData)`  
Vyplní grafický buffer vzorem ze zadaného bajtu. Normálně se používá pro nastavení všech bajtů na bílou (0x00).

`int tpSetPixel(int x, int y, uint8_t ucColor)`  
Nastaví (`ucColor` = 1) nebo smaže (`ucColor` = 0) jeden pixel grafického bufferu na souřadnicích `x`, `y`.

`void tpDrawLine(int x1, int y1, int x2, int y2, uint8_t ucColor)`  
Nakreslí rovnou čáru do grafického bufferu zadané barvy (1 = černá, 0 = bílá).

`void tpPrintBuffer(void)`  
Odešle aktuální grafický buffer na aktuálně připojenou tiskárnu. Vytiskne celý grafický buffer na jeden průchod.

`void tpWriteRawData(uint8_t *pData, int iLen)`  
Odešle hrubá data přímo na připojenou tiskárnu. Použitelné pro experimentování se speciálními funkcemi vaší tiskárny.

`void tpSetEnergy(int iEnergy);`  
Nastaví množství energie pro tisk. Větší energie znamená pomalejší tisk s krásným kontrastem, nižší energie znamená rychlejší tisk s horším kontrastem. Hodnoty mezi 2000 až 5000 znamenají rychlejší tisk s nižší kvalitou; hodnoty okolo 6000 znamenají běžnou kvalitu; hodnoty větší než 8000 znamenají krásnější, pomaleji tištěné obrázky. Dostupné pro kočičkové tiskárny.
