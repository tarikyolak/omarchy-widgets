# tamil

A full-screen **Tamil Nadu face**: a home page of its own, left of home (one swipe right from home
on a phone with this launcher). What it shows:

- the **daily Thirukkural** — the couplet in Tamil with its adhigaram and number, Thiruvalluvar's
  portrait beside it, and G. U. Pope's English couplet under it
- a **photo of the landmark** of the district the phone is in (all 38 districts of Tamil Nadu, plus
  India and world landmarks as fallbacks), with the weather
- a **Tamil monthly calendar** with the day and events, the time and day progress
- battery, storage, alarm, quick switches, volume, and a full **now-playing** card

It runs no shell commands and installs no packages. It reads only what its review lists: the
phone's approximate location (for the district and weather), what's playing (which Android ties to
notification access), and calendar events.

The location, rounded to about 1 km, goes to [BigDataCloud](https://www.bigdatacloud.com) for the
district's name and to [wttr.in](https://wttr.in) for the weather. Photos load from Wikimedia, and
outside India the city's name goes to Wikipedia for its article's picture.

## Credits

### Thirukkural

- **Tamil text:** the Thirukkural of Thiruvalluvar — an ancient work, public domain. The
  machine-readable text is from [tk120404/thirukkural](https://github.com/tk120404/thirukkural)
  (Apache-2.0).
- **English couplets:** **G. U. Pope's** translation, *The Sacred Kural* (1886) — public domain,
  as carried in that same dataset (`couplet` field). An earlier draft of this face used Kavi Yogi
  Shuddhananda Bharati's English translation; it is still in copyright, so it was replaced with
  Pope's.

### Thiruvalluvar portrait

The picture beside the kural is a crop of
["Thiruvalluvar 1003" by AranVivek](https://commons.wikimedia.org/wiki/File:Thiruvalluvar_1003.jpg),
a seated painting of the poet with his stylus and palm leaf, **CC0** (public domain
dedication), via Wikimedia Commons. It is embedded in the file; CC0 places it in the public
domain, the code of the face under MIT.

### Landmark photos

All from Wikimedia Commons (and one from en.wikipedia.org), each under the free license below;
the link goes to the file page, which carries the full attribution:

| key | photo | author | license |
| --- | --- | --- | --- |
| `acacia` | [Tarangire Natpark800600](https://commons.wikimedia.org/wiki/File:Tarangire-Natpark800600.jpg) | ProfessorX | Public domain |
| `alps` | [Matterhorn from Domhütte 2](https://commons.wikimedia.org/wiki/File:Matterhorn_from_Domh%C3%BCtte_-_2.jpg) | Photo: chil, on Camptocamp.org Derivative work:Zacha… | CC BY-SA 3.0 |
| `ariyalur` | [GangaiKonda Cholapuram(Front View)](https://commons.wikimedia.org/wiki/File:GangaiKonda_Cholapuram%28Front_View%29.JPG) | Ssriraman | CC BY-SA 3.0 |
| `arunachala` | [Arunachala Hill view from Anna Arch junction in Turuvannamalai](https://commons.wikimedia.org/wiki/File:Arunachala_Hill_view_from_Anna_Arch_junction_in_Turuvannamalai.jpg) | Adityamadhav83 | CC BY 4.0 |
| `big_ben` | [Elizabeth Tower and the north front of the Palace of Westminster, London](https://commons.wikimedia.org/wiki/File:Elizabeth_Tower_and_the_north_front_of_the_Palace_of_Westminster%2C_London.jpg) | Christian David | CC BY-SA 4.0 |
| `brandenburg` | [Brandenburger Tor abends](https://commons.wikimedia.org/wiki/File:Brandenburger_Tor_abends.jpg) | Thomas Wolf, www.foto-tw.de | CC BY-SA 3.0 |
| `burj` | [Burj Khalifa (worlds tallest building) and the Dubai skyline (25781049892)](https://commons.wikimedia.org/wiki/File:Burj_Khalifa_%28worlds_tallest_building%29_and_the_Dubai_skyline_%2825781049892%29.jpg) | imran shahabuddin | CC BY 2.0 |
| `castle` | [Schloss Neuschwanstein (45 mm)](https://commons.wikimedia.org/wiki/File:Schloss_Neuschwanstein_%2845_mm%29.jpg) | AuHaidhausen | CC BY 4.0 |
| `chengalpattu` | [Vedanthangal Lake](https://commons.wikimedia.org/wiki/File:Vedanthangal_Lake.JPG) | Phoenix bangalore | Public domain |
| `chennai_assembly` | [Tamil Nadu legislative assembly secretariat complex as seen from Chennai MRTS](https://commons.wikimedia.org/wiki/File:Tamil_Nadu_legislative_assembly-secretariat_complex_as_seen_from_Chennai_MRTS.JPG) | Prateek Karandikar | CC BY-SA 4.0 |
| `chennai_corporation` | [Ripon Building aerial view](https://commons.wikimedia.org/wiki/File:Ripon_Building_aerial_view.jpg) | Saiphani02 | CC BY-SA 4.0 |
| `chennai_lighthouse` | [Chennai Lighthouse, Marina Beach, Chennai 01](https://commons.wikimedia.org/wiki/File:Chennai_Lighthouse%2C_Marina_Beach%2C_Chennai_01.jpg) | Pinakpani | CC BY 4.0 |
| `christ_redeemer` | [Christ the Redeemer Cristo Redentor](https://commons.wikimedia.org/wiki/File:Christ_the_Redeemer_-_Cristo_Redentor.jpg) | Arne Müseler | CC BY-SA 3.0 de |
| `cn_tower` | [Toronto CN tower and Canadian flag skyline](https://commons.wikimedia.org/wiki/File:Toronto-CN-tower-and-Canadian-flag-skyline.jpg) | Jchmrt | CC BY-SA 4.0 |
| `coimbatore` | [Maruthamalai Rajagopuram 1](https://commons.wikimedia.org/wiki/File:Maruthamalai_Rajagopuram_1.jpg) | Booradleyp1 | CC BY-SA 3.0 |
| `colosseum` | [Colosseo 2020](https://commons.wikimedia.org/wiki/File:Colosseo_2020.jpg) | FeaturedPics | CC BY-SA 4.0 |
| `cuddalore` | [Inside Pichavaram Mangrove Forest](https://commons.wikimedia.org/wiki/File:Inside_Pichavaram_Mangrove_Forest.jpg) | Satdeep Gill | CC BY-SA 4.0 |
| `dharmapuri` | [Hogenakkal Falls Close](https://commons.wikimedia.org/wiki/File:Hogenakkal_Falls_Close.jpg) | Mithun Kundu | CC BY-SA 3.0 |
| `dindigul` | [24Dindigul](https://commons.wikimedia.org/wiki/File:24Dindigul.jpg) | A.D.G. Shelley | Public domain |
| `eiffel` | [Tour Eiffel Wikimedia Commons (cropped)](https://commons.wikimedia.org/wiki/File:Tour_Eiffel_Wikimedia_Commons_%28cropped%29.jpg) | Benh LIEU SONG | Public domain |
| `erode` | [Cauvery at Erode](https://commons.wikimedia.org/wiki/File:Cauvery_at_Erode.JPG) | Kamal Chid | Public domain |
| `gateway_india` | [Mumbai 03 2016 30 Gateway of India](https://commons.wikimedia.org/wiki/File:Mumbai_03-2016_30_Gateway_of_India.jpg) | A.Savin | FAL |
| `golden_gate` | [Golden Gate Bridge as seen from Battery East](https://commons.wikimedia.org/wiki/File:Golden_Gate_Bridge_as_seen_from_Battery_East.jpg) | Frank Schulenburg | CC BY-SA 4.0 |
| `great_wall` | [The Great Wall of China at Jinshanling edit](https://commons.wikimedia.org/wiki/File:The_Great_Wall_of_China_at_Jinshanling-edit.jpg) | Severin.stalder | CC BY-SA 3.0 |
| `hawa_mahal` | [East facade Hawa Mahal Jaipur from ground level (July 2022) img 01](https://commons.wikimedia.org/wiki/File:East_facade_Hawa_Mahal_Jaipur_from_ground_level_%28July_2022%29_-_img_01.jpg) | Chainwit. | CC BY-SA 4.0 |
| `howrah` | [Howrah bridge at night](https://commons.wikimedia.org/wiki/File:Howrah_bridge_at_night.jpg) | Apoorva Karlekar | CC BY-SA 4.0 |
| `igloo` | [Igloos](https://commons.wikimedia.org/wiki/File:Igloos.jpg) | Drawn by unknown artist based on sketches by C.F. Ha… | Public domain |
| `india_ashoka` | [Sarnath capital](https://commons.wikimedia.org/wiki/File:Sarnath_capital.jpg) | Chrisi1964 | CC BY-SA 4.0 |
| `india_gate` | [India Gate (All India War Memorial)](https://commons.wikimedia.org/wiki/File:India_Gate_%28All_India_War_Memorial%29.jpg) | Quintin Soloviev | CC BY 4.0 |
| `kallakurichi` | [Ulagalantha perumal.j](https://commons.wikimedia.org/wiki/File:Ulagalantha_perumal.j.jpg) | Venkatasubramaniyaiyer | CC BY-SA 4.0 |
| `kancheepuram` | [7th century Sri Kailashnathar Temple Kanchipuram Tamil Nadu India 01 (11)](https://commons.wikimedia.org/wiki/File:7th_century_Sri_Kailashnathar_Temple_Kanchipuram_Tamil_Nadu_India_01_%2811%29.jpg) | Bikash Das from bangalore, india | CC BY 2.0 |
| `kanyakumari` | [RockMemorial](https://commons.wikimedia.org/wiki/File:RockMemorial.jpg) | Gan13166 | CC BY-SA 4.0 |
| `karur` | [City of karur](https://commons.wikimedia.org/wiki/File:City_of_karur.jpg) | Vijaya231 | CC BY-SA 4.0 |
| `krishnagiri` | [Krishnagiri temple](https://commons.wikimedia.org/wiki/File:Krishnagiri_temple.jpg) | Sakthibalan | CC BY-SA 4.0 |
| `liberty` | [Front view of Statue of Liberty (cropped)](https://commons.wikimedia.org/wiki/File:Front_view_of_Statue_of_Liberty_%28cropped%29.jpg) | AskALotl | CC0 |
| `madurai` | [An aerial view of Madurai city from atop of Meenakshi Amman temple](https://commons.wikimedia.org/wiki/File:An_aerial_view_of_Madurai_city_from_atop_of_Meenakshi_Amman_temple.jpg) | எஸ்ஸார் | CC BY 3.0 |
| `mayiladuthurai` | [Gopura of the Mayuranathaswamy Temple](https://commons.wikimedia.org/wiki/File:Gopura_of_the_Mayuranathaswamy_Temple.jpg) | En.saravanan | CC BY-SA 4.0 |
| `merlion` | [Singapore Skyline 2019 10](https://commons.wikimedia.org/wiki/File:Singapore_Skyline_2019-10.jpg) | Unwicked | CC BY-SA 4.0 |
| `nagore` | [Nagore dargah](https://commons.wikimedia.org/wiki/File:Nagore_dargah.jpg) | sundaramrajaraman | CC BY 3.0 |
| `namakkal` | [நாமக்கலில் உள்ள நரசிம்மர் ஆலயம்](https://commons.wikimedia.org/wiki/File:%E0%AE%A8%E0%AE%BE%E0%AE%AE%E0%AE%95%E0%AF%8D%E0%AE%95%E0%AE%B2%E0%AE%BF%E0%AE%B2%E0%AF%8D_%E0%AE%89%E0%AE%B3%E0%AF%8D%E0%AE%B3_%E0%AE%A8%E0%AE%B0%E0%AE%9A%E0%AE%BF%E0%AE%AE%E0%AF%8D%E0%AE%AE%E0%AE%B0%E0%AF%8D_%E0%AE%86%E0%AE%B2%E0%AE%AF%E0%AE%AE%E0%AF%8D.jpg) | Ilasun | CC BY-SA 3.0 |
| `nilgiris_train` | [NMR train at Ketti 05 02 26 75](https://commons.wikimedia.org/wiki/File:NMR_train_at_Ketti_05-02-26_75.jpeg) | A.M.Hurrell (photo)No machine-readable author provid… | CC BY 2.5 |
| `pagoda` | [Horyu ji09s3200](https://commons.wikimedia.org/wiki/File:Horyu-ji09s3200.jpg) | 663highland | CC BY 2.5 |
| `perambalur` | [Vallikandapuram temple gopuram](https://commons.wikimedia.org/wiki/File:Vallikandapuram_temple_gopuram.jpg) | Harishankar1991 | CC BY-SA 3.0 |
| `petronas` | [Petronas Towers at Night from the base upwards](https://commons.wikimedia.org/wiki/File:Petronas_Towers_at_Night_-_from_the_base_upwards.jpg) | Dcubillas | CC BY-SA 3.0 |
| `pudukkottai` | [A aesthetic entrance in Sittanavasal](https://commons.wikimedia.org/wiki/File:A_aesthetic_entrance_in_Sittanavasal.JPG) | Thamizhpparithi Maari | CC BY-SA 3.0 |
| `pyramids` | [Great Pyramid of Giza Pyramid of Khufu](https://commons.wikimedia.org/wiki/File:Great_Pyramid_of_Giza_-_Pyramid_of_Khufu.jpg) | Douwe C. van der Zee | CC BY-SA 4.0 |
| `rameswaram` | [Ramanathaswamy temple7](https://commons.wikimedia.org/wiki/File:Ramanathaswamy_temple7.JPG) | Ssriram mt | CC BY-SA 4.0 |
| `ranipet` | [Delhi gate river side view](https://commons.wikimedia.org/wiki/File:Delhi_gate_-_river_side_view.jpg) | Priasai | CC BY-SA 3.0 |
| `salem_yercaud` | [Yercaud lake](https://commons.wikimedia.org/wiki/File:Yercaud_lake.jpg) | Riju K | CC BY-SA 2.0 |
| `sivaganga` | [The Chettinad palace karaikudi 2013 09 07 00 11](https://commons.wikimedia.org/wiki/File:The_Chettinad_palace_karaikudi_2013-09-07_00-11.jpg) | User:Karthick jack | CC BY-SA 3.0 |
| `skyline` | [Burj Khalifa](https://en.wikimedia.org/wiki/File:Burj_Khalifa.jpg) | Donaldytong | CC-BY-SA-3.0 |
| `st_basil` | [Saint Basil's Cathedral in Moscow](https://commons.wikimedia.org/wiki/File:Saint_Basil%27s_Cathedral_in_Moscow.jpg) | Tsy1980 | CC BY-SA 4.0 |
| `sydney_opera` | [Sydney opera house side view](https://commons.wikimedia.org/wiki/File:Sydney_opera_house_side_view.jpg) | Mfield, Matthew Field, http://www.photography.mattfi… | CC BY-SA 3.0 |
| `taj_mahal` | [Taj Mahal (Edited)](https://commons.wikimedia.org/wiki/File:Taj_Mahal_%28Edited%29.jpeg) | Yann; edited by Jim Carter | CC BY-SA 4.0 |
| `tenkasi` | [Courtallam](https://commons.wikimedia.org/wiki/File:Courtallam.jpg) | Mdsuhail at English Wikipedia | CC BY-SA 3.0 |
| `thanjavur` | [Brihadisvara Temple during Maha Shivaratri WUS03611 (edit)](https://commons.wikimedia.org/wiki/File:Brihadisvara_Temple_during_Maha_Shivaratri-WUS03611_%28edit%29.jpg) | Original: Rainer Halama Derivative work: UnpetitproleX | CC BY-SA 4.0 |
| `theni` | [Theniviewfromforestroad1](https://commons.wikimedia.org/wiki/File:Theniviewfromforestroad1.jpg) | Thenikumar | CC BY-SA 4.0 |
| `thoothukudi` | [Thiruchendur11](https://commons.wikimedia.org/wiki/File:Thiruchendur11.jpg) | Ssriram mt | CC BY-SA 4.0 |
| `tirunelveli` | [Nellaiappar temple tower](https://commons.wikimedia.org/wiki/File:Nellaiappar_temple_tower.jpg) | Theni.M.Subramani | CC BY-SA 3.0 |
| `tirupattur` | [Javadi Hills](https://commons.wikimedia.org/wiki/File:Javadi_Hills.jpg) | Karthik Easvur | CC BY-SA 4.0 |
| `tiruppur` | [Noyyal River in Tiruppur JEG0334](https://commons.wikimedia.org/wiki/File:Noyyal_River_in_Tiruppur_JEG0334.jpg) | PJeganathan | CC BY-SA 4.0 |
| `tiruvallur` | [Tiruvallur HD Image](https://commons.wikimedia.org/wiki/File:Tiruvallur_HD_Image.jpg) | Saravanandarling | CC BY-SA 4.0 |
| `tiruvarur_chariot` | [Thyagarajar temple, Tiruvarur (9)](https://commons.wikimedia.org/wiki/File:Thyagarajar_temple%2C_Tiruvarur_%289%29.jpg) | Ssriram mt | CC BY 4.0 |
| `tn_emblem` | [Shore Temple Mamallapuram Tamil Nadu N TN C55](https://commons.wikimedia.org/wiki/File:Shore_Temple_-Mamallapuram_-Tamil_Nadu_-N-TN-C55.jpg) | Swarna1311 | CC BY-SA 4.0 |
| `tokyo_tower` | [Tokyo Tower 2023](https://commons.wikimedia.org/wiki/File:Tokyo_Tower_2023.jpg) | Akonnchiroll | CC BY-SA 4.0 |
| `trichy_rockfort` | [Rock Fortress Tiruchirappalli India](https://commons.wikimedia.org/wiki/File:Rock_Fortress_-_Tiruchirappalli_-_India.JPG) | Adam Jones Adam63 | CC BY-SA 3.0 |
| `vadapalani` | [Vadapalani Murugan Kovil](https://commons.wikimedia.org/wiki/File:Vadapalani_Murugan_Kovil.jpg) | Ashwin Kumar | CC BY-SA 2.0 |
| `vellore_fort` | [Vellorefort](https://commons.wikimedia.org/wiki/File:Vellorefort.jpg) | Chandrachoodan Gopalakrishnan from Chennai, India | CC BY-SA 2.0 |
| `vidhana` | [Lighting of Vidhana Soudha](https://commons.wikimedia.org/wiki/File:Lighting_of_Vidhana_Soudha.jpg) | Yashaswi.jayakumar | CC BY-SA 4.0 |
| `viluppuram` | [Glory Of Viluppuram 2](https://commons.wikimedia.org/wiki/File:Glory_Of_Viluppuram_2.jpg) | Manivanswiki | CC BY-SA 3.0 |
| `virudhunagar` | [விருதுநகர் (விருதுபட்டி)](https://commons.wikimedia.org/wiki/File:%E0%AE%B5%E0%AE%BF%E0%AE%B0%E0%AF%81%E0%AE%A4%E0%AF%81%E0%AE%A8%E0%AE%95%E0%AE%B0%E0%AF%8D_%28%E0%AE%B5%E0%AE%BF%E0%AE%B0%E0%AF%81%E0%AE%A4%E0%AF%81%E0%AE%AA%E0%AE%9F%E0%AF%8D%E0%AE%9F%E0%AE%BF%29.JPG) | Arunankapilan | CC BY-SA 3.0 |
| `wat_arun` | [เจดีย์ประธานทรงปรางค์วัดอรุณ2](https://commons.wikimedia.org/wiki/File:%E0%B9%80%E0%B8%88%E0%B8%94%E0%B8%B5%E0%B8%A2%E0%B9%8C%E0%B8%9B%E0%B8%A3%E0%B8%B0%E0%B8%98%E0%B8%B2%E0%B8%99%E0%B8%97%E0%B8%A3%E0%B8%87%E0%B8%9B%E0%B8%A3%E0%B8%B2%E0%B8%87%E0%B8%84%E0%B9%8C%E0%B8%A7%E0%B8%B1%E0%B8%94%E0%B8%AD%E0%B8%A3%E0%B8%B8%E0%B8%932.jpg) | Mastertongapollo | CC BY-SA 4.0 |
| `windmill` | [KinderdijkMolens02](https://commons.wikimedia.org/wiki/File:KinderdijkMolens02.jpg) | Lucas Hirschegger | CC BY-SA 3.0 |

### Also shown

For a place with no curated photo (outside India), the face shows the lead image of that place's
Wikipedia article, from the Wikipedia REST summary API; its author and license are on the
article's file page.
