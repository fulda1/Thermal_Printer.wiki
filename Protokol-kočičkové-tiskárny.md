# Protokol používaný tiskárnou "kočičkou"

Obecně tiskárna používá Little endian řazení bajtů. To znamená:
* Šestnáctibitová čísla se odesílají nejprve `% 256` a potom `/ 256` část (méně významná část jde první.
* Méně významné bity se tisknou vlevo (bitové hodnoty: 01234567)

Struktura paketu:  
0x51 0x78 CC DD LL LH ....... CRC 0xFF  
**0x51 0x78** hlavička paketu (STX)  
**CC** = příkaz v paketu  
**DD** = směr 0 - příkaz (odesláno do tiskárny) 1 - odpověď (přijato z tiskárny)  
**LL** = délka dat, spodní bajt ( délka % 256 ; délka & 0xFF)  
**LH** = délka dat, horní bajt ( délka / 256 ; délka >> 8)  
**data** = efektivní data, nebo parametry příkazu  
**CRC** = CRC 8 kontrolní součet datové části (nezahrnuje příkaz a podobně)  
**0xFF** = Ukončení paketu (ETX)  
  
Známé příkazy:  
`0xA0` Zatáhnout papír - Data: počet řádek o které se posune papír zpět  
`0xA1` Vysunout papír - Data: počet řádek o které se posune papír dopředu  
`0xA2` Data pro tisk - Řádka, která má být vytištěna. bit s hodnotou 0 -> netisknout pixel, bit s hodnotou 1 -> vytisknout pixel  
`0xA3` Požadavek na stav tiskárny - data = 0; Tiskárna odpovídá prostřednictvím notifikace o stavu zařízení (viz dole)  
`0xA4` Nastavení kvality - data 0x31-0x36; pro tiskárnu GB01 vždy 0x33, ostatní hodnoty se chovají stejně  
`0xA5` _???_  
`0xA6` Ovládání rastru - Jedenáct bajtů, všechny konstantní. Jedna sekvence je použitá na začátku tisku, druhá na konci. (příliš nerozumím významu tohoto příkazu)  
... Začátek rastru 0xAA, 0x55, 0x17, 0x38, 0x44, 0x5F, 0x5F, 0x5F, 0x44, 0x38, 0x2C - použito na začátku tisku  
... Konec rastru 0xAA, 0x55, 0x17, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x17 - použito na konci tisku  
`0xA7` _???_  
`0xA8` Požadavek na informace o tiskárně - data 0  
`0xAE` řízení linky - data 0x00 XOn / 0x10 XOff  
`0xAF` Nastavení energie - Data: 1 - 0xFFFF  
`0xBD` Další vysunutí papíru - Data: jeden bajt, nastavení "rychlosti" specifické pro zařízení, nastavení 0x19 pro vysunutí čistého papíru  
`0xBE` Režim tisku - Data: 1 pro text, 0 pro obrázky (text není podporovaný!)  
  
  
Odpověď na příkaz 0xA3 - Požadavek na stav tiskárny  
odpověď 1 až 3 bajty  
bity v prvním bajtu:  
1 - senzor papíru (0x01) - papír není přítomen, nebo jsou dvířka papíru otevřená  
2 - kryt (0x02)  
3 - přehřátí tiskové hlavy (0x04)  
4 - slabá baterie (0x08)  
8 - _BUSY_ (0x80) - Pravděpodobně znamená probíhající tisk. Nevím, kdy může tento příznak přijít.  
Pro přijímání zpětných odpovědí musí být nastaven notify callback (na notifikačním UUID)  
Význam bajtů 2 a 3 mi není znám.  

Několik příkladů:  
`0x51 0x78 0xA3 0x01 0x03 0x00 0x00 0x11 0x25 0xB9 0xFF`  - normální tisk - po zapnutí tiskárny  
`0x51 0x78 0xA3 0x01 0x03 0x00 0x00 0x10 0x25 0xAC 0xFF`  - normální tisk - po chybě  
`0x51 0x78 0xA3 0x01 0x03 0x00 0x01 0x1B 0x25 0x50 0xFF`  - dvířka papíru jsou otevřená  
`0x51 0x78 0xA3 0x01 0x03 0x00 0x01 0x1B 0x25 0x50 0xFF`  - není papír  
  
  
Odpověď na požadavek na informace o tiskárně 0xA8: `0x51 0x78 0xA8 0x01 0x10 0x0 0x23 0x00 0x03 0x31 0x2E 0x31 0x2E 0x32 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0xA3 FF`  
Jako ascii hodnoty:  
`0x23 #`  
`0x00`  
`0x03`  
`0x31 1`  
`0x2E .`  
`0x31 1`  
`0x2E .`  
`0x32 2`  
`0x00`  
`0x00`  
`0x00`  
`0x00`  
`0x00`  
`0x00`  
`0x00`  
`0x00`  
`0xA3`  
`0xFF`  

## UUIDs
Vidím jedno UUID **Service** `0xAR30` se šesti charakteristikami:  
`0xAE01` - Write no response - používá se při tisku  
`0xAE02` - Notify - používá se pro příjem notifikací na příkazy 0xA3 a 0xA8  
`0xAE03` - Write no response  
`0xAE04` - Notify  
`0xAE05` - Indicate  
`0xAE10` - Read, Write  
Bohužel nevím, jaký je význam spodních čtyř.  

Výrobce SoIC chipu : ZhuHai JieLi trchnology Co, Ltd www.zh-jieli.com https://github.com/orgs/Jieli-Tech/repositories

Pokud máte nějaké další informace, neváhejte mne kontaktovat na ![email](http://fucik.name/podpis.gif)
