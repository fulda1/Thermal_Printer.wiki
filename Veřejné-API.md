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
Zahájí BLE vyhledávání (scan) vyjmenovaného zařízení po dobu iSeconds.  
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
Pro vytváření a tisk grafiky, je nutné, definovat prostor v RAM, kde se bude ukládat obrázek před jeho odesláním do tiskárny. Jelikož tiskárna používá 1 bit na pixel, množství paměti není příliš veliké. Tiskárny se šířkou 57 mm mají maximální šířku 384 pixelů, tiskárny se šířkou 80 mm mají maximálně 576 pixelů. Ty se převedou na 48, respektive 72 bajtů. Práce se čtvercovým obrázkem 384x384 pixelů vyžaduje 48x384 = 18432 bajtů RAM. Použijte tuto funkci, aby jste předali buffer, který jste alokovali, aby jste umožnili tisk grafiky. Jelikož poskytujete ukazatel, můžete alokovat tento bufer jak staticky, tak dinamicky. Z pohledu použití knihovny není potřebné vědět tyto informace, ale pokud potřebujete přímý přístup k pixelu. Interně jsou uložené horizontálně s nejvýznamějším bitem (MSB - 0x80) vlevo. Například, pokud máme pixely (0,0),(1,0) a (4,0) (3 pixely na řádce 0) jsou nastaveny, hodnota bajtu na pozici 0 bude 0xC8.

`void tpSetFont(int iFont, int iUnderline, int iDoubleWide, int iDoubleTall, int iEmphasized)`  
Pro tiskárny, které podporují tisk ASCII textu, tímto příkazem můžete nastavit velikost textu a jeho atributy. iFont může být buď FONT_12x24 nebo FONT_9x17.

`void tpQRCode(char *string)`  
Tisk dvourozměrného (QR) kódu ze zadaného (nulou ukončeného) řetězce. Ne všechny tiskárny podporují tisk čárových kódů. Zarovnávání textu ovlivňuje polohu kódu na papíře.

`void tp1DBarcode(int iType, int iHeight, char *szData, int iTextPos)`  
Tisk jednorozměrného čárového kódu. Ne všechny tiskárny podporují tisk čárových kódů, a ty které jej podporují nemusí podporovat všechny typy. Čitelný text obsahu čárového kódu může být vytištěn pod kód, nad kód, obojí, nebo vůbec. Ne všechny tiskárny podporují všechny možnosti. Parametr iType specifikuje typ čárového kódu. Může se jednat o tyto typy:  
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

Výška iHeight je počet pixelů, které má kód na výšku. szData ukazuje na nulou zakončený ASCII řetězec, obsahující data k vytištění a nakonec iTextPos může být: BARCODE_TEXT_NONE, BARCODE_TEXT_ABOVE, BARCODE_TEXT_BELOW, BARCODE_TEXT_BOTH.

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
This function prints a single line of text (C-string) using a custom font in Adafruit_GFX format and advances the line. The x value is the starting pixel column. Any pixels which go beyond the right edge (max printing width) will be truncated.

`void tpGetStringBox(GFXfont *pFont, char *szMsg, int *width, int *top, int *bottom)`  
Gets the bounding rectangle of a C-string printed in the given font. Use this with the tpPrintCustomText() function to know how large your string is. The top and bottom values can be (and usually are) negative numbers since this refers to the space above the 'baseline' of the character.

`int tpDrawCustomText(GFXfont *pFont, int x, int y, char *szMsg)`  
Like the tpPrintCustomText() function, this draws the text with the given font into a graphics buffer previously specified by tpSetBackBuffer(). The x,y coordinate is the starting point of the text baseline; remember that the text is drawn mostly above the baseline. For example, telling it to draw at 0,0 will result in nearly nothing visible since most of the text will lie above 0.

`int tpDrawText(int x, int y, char *pString, int iFontSize, int bInvert)`  
Draws text with one of the built-in fonts into the graphics buffer starting at the given x,y coordinate. For this text, the x,y represents the upper left corner of the bounding box of the fixed sized characters. The font can be specified as FONT_SMALL (8x8) or FONT_LARGE (16x24).

`int tpLoadBMP(uint8_t *pBMP, int bInvert, int iXOffset, int iYOffset)`  
Loads a Windows format BMP (1-bit per pixel) at the given x,y coordinates. The pointer passed should point to the start of the BMP file data (the BMPHEADER). The invert flag allows you to invert black/white pixels.

`void tpFill(unsigned char ucData)`  
Fill the graphics buffer with the given byte pattern. Normally you would use this to set all of the bytes to white (0x00).

`int tpSetPixel(int x, int y, uint8_t ucColor)`  
Set (color 1) or clear (color 0) a single pixel of the graphics buffer.

`void tpDrawLine(int x1, int y1, int x2, int y2, uint8_t ucColor)`  
Draw a straight line in the graphics buffer of the given color (1 = black, 0 = white).

`void tpPrintBuffer(void)`  
Send the current graphics buffer to the currently connected printer. This will print the entire graphics buffer in a single pass.

`void tpWriteRawData(uint8_t *pData, int iLen)`  
Send your own raw data directly to the connected printer. Useful for experimenting with unique functions on your particular device.

`void tpSetEnergy(int iEnergy);`  
Set energy used for printing. Bigger energy mean slower print with nice contrast, lower energy mean faster print with poor contrast. Values 2000 to 5000 mean fast less quality print; values about 6000 mean normal quality; values 8000+ mean nice, but slower print.  
Not all printers support this command. Tested on cat printer.
