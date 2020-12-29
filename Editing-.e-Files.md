The tool for editing `.e` files is [BinJ Editor](https://github.com/Ich73/BinJEditor).  
  
Navigation:
  1. [Import](#import)
  2. [Edit](#edit)
  3. [Export](#export)
  4. [Details](#details)
     1. [Demo](#demo)
     2. [Field](#field)

### Import
  * Run `BinJEditor.exe`
  * Select `File > Import...`
    * Go to `DQM2-Translation/Event_JA/Demo` or `DQM2-Translation/Event_JA/Field`
    * Select the `<name>.e` file you want to edit
  * Select `File > Apply Patch...`
    * Go to `DQM2-Translation/Event_<LANG>/Demo` or `DQM2-Translation/Event_<LANG>/Field`
      * where `<LANG>` is the language you want to translate to (e.g. `EN`)
    * Select the corresponding `<name>.patE` file
  * Select `File > Save As...`
    * Go to `DQM2-Translation/Event_<LANG>/Demo` or `DQM2-Translation/Event_<LANG>/Field`
    * Name the file `<name>.savE`

### Edit
  * Select `File > Open...`
    * Go to `DQM2-Translation/Event_<LANG>/Demo` or `DQM2-Translation/Event_<LANG>/Field`
    * Select the file `<name>.savE`
  * More on editing using BinJ Editor can be found in the [BinJ Editor Manual](https://github.com/Ich73/BinJEditor/wiki/BinJ-Editor-Manual)
  * Select `File > Save`

### Export
You don't have to export anything manually. This is all done by the [Translation Toolkit](https://github.com/Ich73/TranslationToolkit) as described in [Developing Translations](https://github.com/Ich73/DQM2-FanTranslation/wiki/Developing-Translations).

-----

### Details

_Important Note:_ The dialog texts spoken by Cobi or Tara consist of two parts separated by the separator token `[SEP]`, where the first half is the text that Tara says and the second half is the text that Cobi says. It is important to keep both texts and the special symbols `[#F6][#08]` and `[#F5][#08]`.

#### Demo

Those files store cutscene data. Note that some of them only contain code and no text (_empty_), or are used as test (_test_) or dummy (_dummy_) scripts.

| File         | Description |
| ------------ | ----------- |
| `demo000.e`  | _test_ |
| `demo001.e`  | _empty_ |
| `demo002.e`  | _empty_ |
| `demo003.e`  | start new adventure, on the ship (→ `demo281.e`) |
| `demo004.e`  | _empty_ |
| `demo005.e`  | _empty_ |
| `demo006.e`  | start new adventure, at the Monster Farm |
| `demo007.e`  | first steps, before entering Coastside |
| `demo008.e`  | _dummy_ |
| `demo009.e`  | _dummy_ |
| `demo010.e`  | first steps, enter Strange Cave |
| `demo011.e`  | first steps, climb ladder in Strange Cave |
| `demo012.e`  | first steps, obtain Montner |
| `demo013.e`  | first steps, return to Monster Farm (→ `demo268.e`) |
| `demo014.e`  | first steps, conversation with Mom (→ `demo261.e`) |
| `demo015.e`  | _empty_ |
| `demo016.e`  | visit market, leave Eastend and meet Prince and Rottney |
| `demo017.e`  |  |
| `demo018.e`  |  |
| `demo019.e`  |  |
| `demo020.e`  |  |
| `demo021.e`  |  |
| `demo022.e`  |  |
| `demo023.e`  |  |
| `demo024.e`  |  |
| `demo025.e`  | _empty_ |
| `demo026.e`  |  |
| `demo027.e`  | _empty_ |
| `demo028.e`  |  |
| `demo029.e`  |  |
| `demo030.e`  |  |
| `demo031.e`  |  |
| `demo032.e`  |  |
| `demo033.e`  |  |
| `demo034.e`  |  |
| `demo035.e`  |  |
| `demo036.e`  |  |
| `demo037.e`  |  |
| `demo038.e`  |  |
| `demo039.e`  |  |
| `demo040.e`  |  |
| `demo041.e`  |  |
| `demo042.e`  |  |
| `demo043.e`  | _empty_ |
| `demo044.e`  |  |
| `demo045.e`  |  |
| `demo046.e`  |  |
| `demo047.e`  |  |
| `demo048.e`  |  |
| `demo049.e`  |  |
| `demo050.e`  |  |
| `demo051.e`  |  |
| `demo052.e`  |  |
| `demo053.e`  |  |
| `demo054.e`  |  |
| `demo055.e`  |  |
| `demo056.e`  |  |
| `demo057.e`  |  |
| `demo058.e`  |  |
| `demo059.e`  |  |
| `demo060.e`  | _empty_ |
| `demo061.e`  |  |
| `demo062.e`  |  |
| `demo063.e`  |  |
| `demo064.e`  |  |
| `demo065.e`  |  |
| `demo066.e`  |  |
| `demo067.e`  |  |
| `demo068.e`  |  |
| `demo069.e`  |  |
| `demo070.e`  |  |
| `demo071.e`  | _empty_ |
| `demo072.e`  |  |
| `demo073.e`  |  |
| `demo074.e`  |  |
| `demo075.e`  |  |
| `demo076.e`  | _empty_ |
| `demo077.e`  | _empty_ |
| `demo078.e`  | _empty_ |
| `demo079.e`  |  |
| `demo080.e`  |  |
| `demo081.e`  |  |
| `demo082.e`  |  |
| `demo083.e`  |  |
| `demo084.e`  |  |
| `demo085.e`  |  |
| `demo086.e`  |  |
| `demo087.e`  | _empty_ |
| `demo088.e`  |  |
| `demo089.e`  |  |
| `demo090.e`  |  |
| `demo091.e`  |  |
| `demo092.e`  |  |
| `demo093.e`  |  |
| `demo094.e`  |  |
| `demo095.e`  |  |
| `demo096.e`  |  |
| `demo097.e`  |  |
| `demo098.e`  |  |
| `demo099.e`  |  |
| `demo100.e`  |  |
| `demo101.e`  |  |
| `demo102.e`  |  |
| `demo103.e`  |  |
| `demo104.e`  |  |
| `demo105.e`  |  |
| `demo106.e`  |  |
| `demo107.e`  |  |
| `demo108.e`  |  |
| `demo109.e`  |  |
| `demo110.e`  |  |
| `demo111.e`  |  |
| `demo112.e`  |  |
| `demo113.e`  | _empty_ |
| `demo114.e`  |  |
| `demo115.e`  |  |
| `demo116.e`  |  |
| `demo117.e`  |  |
| `demo118.e`  |  |
| `demo119.e`  |  |
| `demo120.e`  |  |
| `demo121.e`  |  |
| `demo122.e`  |  |
| `demo123.e`  |  |
| `demo124.e`  | _empty_ |
| `demo125.e`  |  |
| `demo126.e`  |  |
| `demo127.e`  |  |
| `demo128.e`  | _empty_ |
| `demo129.e`  |  |
| `demo130.e`  |  |
| `demo131.e`  |  |
| `demo132.e`  |  |
| `demo133.e`  | _empty_ |
| `demo134.e`  | _empty_ |
| `demo135.e`  |  |
| `demo136.e`  |  |
| `demo137.e`  |  |
| `demo138.e`  |  |
| `demo139.e`  |  |
| `demo140.e`  |  |
| `demo141.e`  |  |
| `demo142.e`  |  |
| `demo143.e`  |  |
| `demo144.e`  |  |
| `demo145.e`  |  |
| `demo146.e`  |  |
| `demo147.e`  |  |
| `demo148.e`  |  |
| `demo149.e`  |  |
| `demo150.e`  |  |
| `demo151.e`  |  |
| `demo152.e`  |  |
| `demo153.e`  |  |
| `demo154.e`  |  |
| `demo155.e`  | _empty_ |
| `demo156.e`  |  |
| `demo157.e`  |  |
| `demo158.e`  |  |
| `demo159.e`  |  |
| `demo160.e`  |  |
| `demo161.e`  |  |
| `demo162.e`  |  |
| `demo163.e`  |  |
| `demo164.e`  |  |
| `demo165.e`  |  |
| `demo166.e`  |  |
| `demo167.e`  | _empty_ |
| `demo168.e`  | _empty_ |
| `demo169.e`  | _empty_ |
| `demo170.e`  | _empty_ |
| `demo171.e`  | _empty_ |
| `demo172.e`  | _empty_ |
| `demo173.e`  |  |
| `demo174.e`  |  |
| `demo175.e`  |  |
| `demo176.e`  |  |
| `demo177.e`  |  |
| `demo178.e`  |  |
| `demo179.e`  |  |
| `demo180.e`  |  |
| `demo181.e`  |  |
| `demo182.e`  |  |
| `demo183.e`  |  |
| `demo184.e`  |  |
| `demo185.e`  |  |
| `demo186.e`  |  |
| `demo187.e`  |  |
| `demo188.e`  |  |
| `demo189.e`  |  |
| `demo190.e`  |  |
| `demo191.e`  |  |
| `demo192.e`  |  |
| `demo193.e`  |  |
| `demo194.e`  |  |
| `demo195.e`  |  |
| `demo196.e`  |  |
| `demo197.e`  | _empty_ |
| `demo198.e`  | _empty_ |
| `demo199.e`  | _empty_ |
| `demo200.e`  | _empty_ |
| `demo201.e`  | _empty_ |
| `demo202.e`  | _empty_ |
| `demo203.e`  | _empty_ |
| `demo204.e`  |  |
| `demo205.e`  | _empty_ |
| `demo206.e`  |  |
| `demo207.e`  |  |
| `demo208.e`  |  |
| `demo209.e`  |  |
| `demo210.e`  |  |
| `demo211.e`  |  |
| `demo212.e`  |  |
| `demo213.e`  |  |
| `demo214.e`  |  |
| `demo215.e`  |  |
| `demo216.e`  |  |
| `demo217.e`  |  |
| `demo218.e`  |  |
| `demo219.e`  |  |
| `demo220.e`  |  |
| `demo221.e`  | _empty_ |
| `demo222.e`  | _empty_ |
| `demo223.e`  | _empty_ |
| `demo224.e`  | _empty_ |
| `demo225.e`  | _empty_ |
| `demo226.e`  | _empty_ |
| `demo227.e`  | _empty_ |
| `demo228.e`  | _empty_ |
| `demo229.e`  | _empty_ |
| `demo230.e`  |  |
| `demo231.e`  |  |
| `demo232.e`  |  |
| `demo233.e`  | _empty_ |
| `demo234.e`  | _empty_ |
| `demo235.e`  | _empty_ |
| `demo236.e`  |  |
| `demo237.e`  |  |
| `demo238.e`  | _empty_ |
| `demo239.e`  | _empty_ |
| `demo240.e`  | _empty_ |
| `demo241.e`  | _empty_ |
| `demo242.e`  | _empty_ |
| `demo243.e`  | _empty_ |
| `demo244.e`  |  |
| `demo245.e`  |  |
| `demo246.e`  | _empty_ |
| `demo247.e`  | _empty_ |
| `demo248.e`  | _empty_ |
| `demo249.e`  | _empty_ |
| `demo250.e`  | _empty_ |
| `demo251.e`  | _empty_ |
| `demo252.e`  | _empty_ |
| `demo253.e`  | _empty_ |
| `demo254.e`  | _empty_ |
| `demo255.e`  | _empty_ |
| `demo256.e`  | _empty_ |
| `demo257.e`  | _empty_ |
| `demo258.e`  | _empty_ |
| `demo259.e`  | _empty_ |
| `demo260.e`  | _empty_ |
| `demo261.e`  | visit market, meet Prince Kameha and Rottney (→ `demo016.e`) |
| `demo262.e`  |  |
| `demo263.e`  |  |
| `demo264.e`  |  |
| `demo265.e`  | _empty_ |
| `demo266.e`  | _empty_ |
| `demo267.e`  |  |
| `demo268.e`  | first steps, family's reaction to Montner (→ `demo014.e`) |
| `demo269.e`  | _empty_ |
| `demo270.e`  |  |
| `demo271.e`  |  |
| `demo272.e`  | _empty_ |
| `demo273.e`  | _empty_ |
| `demo274.e`  | _empty_ |
| `demo275.e`  |  |
| `demo276.e`  | _empty_ |
| `demo277.e`  | _empty_ |
| `demo278.e`  | _empty_ |
| `demo279.e`  |  |
| `demo280.e`  | _empty_ |
| `demo281.e`  | start new adventure, camera pan across the island (→ `demo006.e`) |
| `demo282.e`  | _empty_ |
| `demo283.e`  | _empty_ |
| `demo284.e`  | _empty_ |
| `demo285.e`  | _empty_ |
| `demo286.e`  |  |
| `demo287.e`  |  |
| `demo288.e`  |  |
| `demo289.e`  |  |
| `demo290.e`  |  |
| `demo291.e`  |  |
| `demo300.e`  |  |
| `demo301.e`  |  |
| `demo302.e`  |  |
| `demo303.e`  |  |
| `demo304.e`  |  |
| `demo305.e`  | _empty_ |
| `demo306.e`  |  |
| `demo307.e`  |  |
| `demo308.e`  | _empty_ |
| `demo309.e`  |  |
| `demo310.e`  |  |
| `demo311.e`  | _empty_ |
| `demo312.e`  |  |
| `demo313.e`  | _empty_ |
| `demo314.e`  | _empty_ |
| `demo315.e`  |  |
| `demo316.e`  |  |
| `demo317.e`  |  |
| `demo318.e`  | _empty_ |
| `demo319.e`  |  |
| `demo320.e`  |  |
| `demo321.e`  |  |
| `demo322.e`  |  |
| `demo323.e`  |  |
| `demo324.e`  |  |
| `demo325.e`  |  |
| `demo326.e`  |  |
| `demo327.e`  |  |
| `demo328.e`  |  |
| `demo329.e`  |  |
| `demo330.e`  |  |
| `demo331.e`  |  |
| `demo332.e`  | _empty_ |
| `demo333.e`  |  |
| `demo334.e`  |  |
| `demo335.e`  |  |
| `demo336.e`  |  |
| `demo337.e`  |  |
| `demo338.e`  |  |
| `demo339.e`  |  |
| `demo340.e`  |  |
| `demo341.e`  |  |
| `demo342.e`  | _empty_ |
| `demo343.e`  |  |
| `demo344.e`  |  |
| `demo345.e`  |  |
| `demo346.e`  |  |
| `demo347.e`  |  |
| `demo348.e`  |  |
| `demo349.e`  |  |
| `demo350.e`  |  |
| `demo351.e`  |  |
| `demo352.e`  | _empty_ |
| `demo353.e`  |  |
| `demo354.e`  |  |
| `demo355.e`  |  |
| `demo356.e`  |  |
| `demo357.e`  |  |
| `demo358.e`  |  |
| `demo359.e`  |  |
| `demo360.e`  |  |
| `demo361.e`  |  |
| `demo362.e`  |  |
| `demo363.e`  |  |
| `demo364.e`  |  |
| `demo365.e`  |  |
| `demo366.e`  |  |
| `demo367.e`  |  |
| `demo368.e`  |  |
| `demo369.e`  |  |
| `demo370.e`  |  |
| `demo371.e`  |  |
| `demo372.e`  |  |
| `demo373.e`  |  |
| `demo374.e`  |  |
| `demo375.e`  |  |
| `demo376.e`  |  |
| `demo377.e`  |  |
| `demo378.e`  |  |
| `demo379.e`  |  |
| `demo380.e`  |  |
| `demo381.e`  |  |
| `demo382.e`  |  |
| `demo383.e`  |  |
| `demo384.e`  |  |
| `demo385.e`  |  |
| `demo386.e`  |  |
| `demo387.e`  |  |
| `demo388.e`  |  |
| `demo777.e`  | _empty_ |
| `demo999.e`  | _empty_ |
| `demo1000.e` |  |

#### Field

Those files store dialog texts for a certain location.

| File        | Location [Details] |
| ----------- | ------------------ |
| `DEFAULT.e` | |
| ~~~~~~~~    | ~~~ Oasis Key ~~~ |
| `ADA01.e`   | Canal [Kalka Leader's Hut] |
| `ADB01.e`   | Pyramid 1F |
| `ADB02.e`   | Pryamid 2F |
| `ADB03.e`   | Pyramid 3F |
| `ADC01.e`   | East Cave |
| `ADD01.e`   | |
| `ADD02.e`   | |
| `ADD03.e`   | |
| `ATA01.e`   | Kalka |
| `ATA02.e`   | Private House [Kalka, South-East] |
| `ATA03.e`   | Kalka Inn [Kalka, West] |
| `ATA04.e`   | Kalka Shop [Kalka, East] |
| `ATA05.e`   | Leader's Hut [Kalka, South-West] |
| `ATB01.e`   | Asiya |
| `ATB02.e`   | Throne Room [???] |
| `ATB03.e`   | Treasury [???] |
| `ATB04.e`   | Dungeon [???] |
| `ATB05.e`   | Private House [Asiya, West] |
| `ATB06.e`   | Private House [Asiya, East] |
| `ATB07.e`   | Asiya Bank [Asiya, Center] |
| `ATB08.e`   | Asiya Inn [Asiya, Center] |
| `ATB09.e`   | Asiya Castle [???] |
| `ATC02.e`   | Oasis Camp Inn [Oasis Camp] |
| `AWA01.e`   | Oasis [Main Map] |
| ~~~~~~~~    | ~~~ Pirate Key ~~~ |
| `BDA01.e`   | Mermaid Kingdom |
| `BDB01.e`   | West Cape Cave |
| `BDC01.e`   | |
| `BDC02.e`   | |
| `BDC03.e`   | |
| `BDC04.e`   | |
| `BDC05.e`   | |
| `BDC06.e`   | |
| `BDD01.e`   | |
| `BDD02.e`   | |
| `BDD03.e`   | |
| `BDD04.e`   | |
| `BDE01.e`   | Volcano Cave 1F |
| `BDE02.e`   | Volcano Cave B1 |
| `BDE03.e`   | Volcano Cave B2 |
| `BDF01.e`   | Sea God Temple 1F |
| `BDF02.e`   | Sea God Temple B1 |
| `BDF03.e`   | Sea God Temple B2 |
| `BDG01.e`   | Blue Cavern |
| `BTA01.e`   | Yold |
| `BTA02.e`   | Yold Inn [Yold, South-West] |
| `BTA03.e`   | Yold Shop [Yold, South-East] |
| `BTA04.e`   | Private House [Yold, North-West] |
| `BTA05.e`   | Private House [Yold, North-East] |
| `BTB01.e`   | Polona |
| `BTB02.e`   | Polona Inn [Polona, Center] |
| `BTB03.e`   | Polona Weapon/Bank [Polona, South-East] |
| `BTB04.e`   | Polona Shop [Polona, Center] |
| `BTB05.e`   | Private House [Polona, South-West] |
| `BTB06.e`   | Private House [Polona, South] |
| `BTC01.e`   | Port Ritz |
| `BTC02.e`   | Port Ritz Inn [Port Ritz, North-East] |
| `BTC03.e`   | Port Ritz Bar [Port Ritz, South-West] |
| `BTC04.e`   | Port Ritz Weapon/Shop [Port Ritz, North-West] |
| `BTC05.e`   | Private House [Port Ritz, South] |
| `BTC06.e`   | Port Ritz Shop [Port Ritz, South-East] |
| `BWA01.e`   | Pirate World [Main Map] |
| ~~~~~~~~    | ~~~ Ice Key ~~~ |
| `CDA01.e`   | Spirit Lake |
| `CDB01.e`   | Border Mines |
| `CDB02.e`   | Border Mines 1F |
| `CDB03.e`   | Border Mines B1 |
| `CDB04.e`   | Border Mines B2 |
| `CDB05.e`   | Border Mines 2F |
| `CDC01.e`   | Southern Forest |
| `CDD01.e`   | Ice Tower 1F |
| `CDD02.e`   | Ice Tower 2F |
| `CDD03.e`   | Ice Tower 3F |
| `CDD04.e`   | Ice Tower 4F |
| `CDD05.e`   | Ice Tower 5F |
| `CDE01.e`   | |
| `CDE02.e`   | |
| `CDF01.e`   | Northern Mountains [West Entry] |
| `CDF02.e`   | Northern Mountains [East Entry] |
| `CDG01.e`   | |
| `CDH01.e`   | |
| `CDH02.e`   | |
| `CDH03.e`   | |
| `CTA01.e`   | Norden |
| `CTA02.e`   | Norden Inn [Norden, Center-East] |
| `CTA03.e`   | Norden Shop [Norden, South] |
| `CTA04.e`   | Norden Weapon/Bank [Norden, North-East] |
| `CTA05.e`   | Norden Throne Room [???] |
| `CTA06.e`   | Norden Basement [???] |
| `CTA07.e`   | Private House [Norden, Center-West] |
| `CTA08.e`   | Private House [Norden, North-West] |
| `CTA09.e`   | Norden Palace [???] |
| `CTB01.e`   | Nofor |
| `CTB02.e`   | Nofor Inn [Nofor, North] |
| `CTB03.e`   | Nofor Shop [Nofor, North-East] |
| `CTB04.e`   | Nofor Botanist [Nofor, West] |
| `CTB05.e`   | Private House [Nofor, East] |
| `CTC01.e`   | Westania |
| `CTC02.e`   | Throne Room [???] |
| `CTC03.e`   | Princess Room [???] |
| `CTC04.e`   | Westania Castle [???] |
| `CTD01.e`   | Weston |
| `CTD02.e`   | Weston Inn/Shop [Weston, North-West] |
| `CTD03.e`   | Weston Weapon/Bank [Weston, Center] |
| `CTD04.e`   | Private House [Weston, North] |
| `CTE01.e`   | Eastria |
| `CTE02.e`   | Eastria Inn [Eastria, West] |
| `CTE03.e`   | Eastria Weapon/Shop [Eastria, East] |
| `CTE04.e`   | Eastria Bank [Eastria, North] |
| `CTE05.e`   | Eastria Tutor [Eastria, North-East] |
| `CTE06.e`   | Throne Room [Eastria Castle, North] |
| `CTE07.e`   | Eastria Castle [Eastria, North] |
| `CWA01.e`   | Ice World [Main Map] |
| ~~~~~~~~    | ~~~ Sky Key ~~~ |
| `DDA04.e`   | Sage Tower 4F |
| `DDB03.e`   | Small Cave B2 |
| `DDC01.e`   | Wind Tower 1F |
| `DDD02.e`   | Cemetery Ct. |
| `DDD04.e`   | Cemetery B2 |
| `DDD05.e`   | Cemetery 2F |
| `DDE01.e`   | Monster Castle 1F |
| `DDE02.e`   | Monster Castle 2F |
| `DDE03.e`   | Monster Castle 3F |
| `DDE04.e`   | Monster Castle 4F |
| `DDE05.e`   | Throne Room [???] |
| `DTA01.e`   | Fhunt |
| `DTA02.e`   | Fhunt Inn [Fhunt, East-North] |
| `DTA03.e`   | Fhunt Shop [Fhunt, East-North] |
| `DTA04.e`   | Leader's Hut [Fhunt, East-South] |
| `DTB01.e`   | Pei |
| `DTB02.e`   | Pei Shop [Pei, North-East] |
| `DTB03.e`   | Pei Bank [Pei, South-East] |
| `DTB04.e`   | Pei Inn [Pei, Center] |
| `DTB05.e`   | Pei House [Pei, North-West] |
| `DTC01.e`   | Hitano |
| `DTC02.e`   | Hitano Weapon/Shop [Hitano, North-West] |
| `DTC03.e`   | Hitano Inn/Bar [Hitano, Center-West] |
| `DTC04.e`   | Hitano Bank [Hitano, Center-East] |
| `DTC05.e`   | Leader's Mansion [Hitano, North] |
| `DTC06.e`   | Private House [Hitano, North-West] |
| `DWA01.e`   | Sky World [Main Map] |
| ~~~~~~~~    | ~~~ Limbo Key ~~~ |
| `EDA01.e`   | Darck's Palace Entrance |
| `EDA03.e`   | Darck's Palace |
| `EDA09.e`   | Darck's Throne Room [???] |
| `EDA10.e`   | Darck's Throne Room [???] |
| ~~~~~~~~    | ~~~ Yadorigi Key ~~~ |
| `FDC01.e`   | |
| `FDE01.e`   | |
| `FDF01.e`   | |
| `FDG01.e`   | |
| `FTA01.e`   | Yadorigi Village |
| `FTA02.e`   | Elders House [Yadorigi Village, East] |
| `FTA03.e`   | Yadorigi Weapon/Shop [Yadorigi Village, South-East] |
| `FTA04.e`   | Yadorigi Inn/Bank [Yadorigi Village, South-West] |
| `FTA05.e`   | Private House [Yadorigi Village, North] |
| `FWA01.e`   | Yadorigi Tower [Main Map] |
| `FWA02.e`   | Path 2F |
| `FWA03.e`   | Path 3F |
| `FWA04.e`   | Path 4F |
| `FWA05.e`   | Path 5F |
| `FWA06.e`   | Upper Staircase |
| `FWA07.e`   | Top Floor |
| ~~~~~~~     | ~~~ ??? ~~~ |
| `GDA01.e`   | |
| ~~~~~~~~    | ~~~ Other Keys ~~~ |
| `KAA01.e`   | Metal Area [Metal Area Key] |
| `KAA02.e`   | |
| `KAA03.e`   | |
| `KAA04.e`   | |
| `KAA05.e`   | Meguriai Tower [F-SS Rank Key] |
| ~~~~~~~~    | ~~~ Great Log ~~~ |
| `MAA01.e`   | Castle Entrance |
| `MAA02.e`   | Terrace 2F [Castle] |
| `MAA03.e`   | Terrace 3F [Castle] |
| `MAA04.e`   | Market |
| `MAA05.e`   | Westend [Market] |
| `MAA06.e`   | Eastend [Market] |
| `MAA07.e`   | Lookout [Above Terrace 3F] |
| `MAA08.e`   | Monster Farm (Home) |
| `MAA09.e`   | Monster Land (Sm) [Monster Farm, West] |
| `MAA10.e`   | Monster Land (Lrg) [Monster Farm, South-East] |
| `MAA11.e`   | Monster Arena [Castle Entrance, East] |
| `MAA12.e`   | Coastside [Monster Farm, North-East] |
| `MAA13.e`   | Strange Cave [Coastside] |
| `MAA21.e`   | Castle Main Floor |
| `MAA23.e`   | Starry Shrine [Castle Main Floor] |
| `MAA24.e`   | Great Logs Navel [Castle Main Floor] |
| `MAA25.e`   | Castle 1F |
| `MAA26.e`   | Throne Room [Castle 1F, North] |
| `MAA27.e`   | Kings Room [Castle 1F, West] |
| `MAA28.e`   | Prince's Room [Castle 1F, East] |
| `MAA29.e`   | Treasure Chamber [Terrace 3F, West] |
| `MAA30.e`   | Treasure Chamber [Terrace 3F, East] |
| `MAA31.e`   | Library [Castle Entrance, West] |
| `MAA32.e`   | Monster Arena [Castle Entrance, 2x East] |
| `MAA33.e`   | Medal Grandpa [Westend, West] |
| `MAA34.e`   | Private House [Westend, North-East] |
| `MAA35.e`   | Private House [Westend, South-East] |
| `MAA36.e`   | Poster's House [Westend, North] |
| `MAA37.e`   | Private House [Eastend, West] |
| `MAA38.e`   | Private House [Eastend, East] |
| `MAA39.e`   | Home [Monster Farm] |
| `MAA41.e`   | Bar [Monster Arena, West] |
| `MAA42.e`   | Waiting Room [Monster Arena, East] |
| `MAA43.e`   | Stage [Monster Arena, North] |
| ~~~~~~~~    | ~~~ Miscellaneous ~~~ |
| `OAA01.e`   | Mysterious Door [Key World Beginning] |
| `OAB01.e`   | Ultimate Key Shrine [Yadorigi Tower] |
| `QAA01.e`   | Wi-Fi Lobby |
| `TES06.e`   | |
