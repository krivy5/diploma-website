# Literatúra k diplomovej práci: Automatická detekcia a web scraping realitných ponúk

Všetky záznamy (názov, autori, rok, miesto vydania, DOI/URL) boli overené vo výsledkoch vyhľadávania (ACL Anthology, arXiv, Crossref, ACM/IEEE/PVLDB, repozitáre). Čo sa overiť nepodarilo, je výslovne uvedené. Žiadne súbory neboli sťahované.

Kapitoly: **3** = Pozadie a súvisiaca práca, **5** = Metóda, **6** = Porovnanie s LLM nástrojom.

## 1. Prehľad prác

| # | Citácia | DOI / URL | Kapitola | Prečo |
|---|---------|-----------|----------|-------|
| 1 | Liu, B., Grossman, R., Zhai, Y. (2003). Mining Data Records in Web Pages. KDD 2003, s. 601–606. | https://doi.org/10.1145/956750.956826 | 3, 5 | MDR hľadá opakujúce sa dátové záznamy v strome DOM porovnávaním susedných uzlov, čo je priamy predchodca nášho hľadania kandidátskych zoznamov záznamov. |
| 2 | Zhai, Y., Liu, B. (2005). Web Data Extraction Based on Partial Tree Alignment. WWW 2005, s. 76–85. | https://doi.org/10.1145/1060745.1060761 (DOI sa zhoduje s ACM záznamom podľa vyhľadávania; stránka ACM nebola otvorená) | 3, 5 | DEPTA segmentuje záznamy podľa vizuálnych informácií a zarovnáva polia viacerých záznamov, čo súvisí s našou vizuálnou/štrukturálnou konzistentnosťou kandidátov. |
| 3 | Crescenzi, V., Mecca, G., Merialdo, P. (2001). RoadRunner: Towards Automatic Data Extraction from Large Web Sites. VLDB 2001, s. 109–118. | https://iris.uniroma3.it/handle/11590/308040 (DOI sa nepodarilo overiť) | 3 | Klasický bezdohľadový wrapper z porovnávania HTML stránok; ukazuje, že extrakciu možno odvodiť deterministicky bez jazykového modelu. |
| 4 | Ferrara, E., De Meo, P., Fiumara, G., Baumgartner, R. (2014). Web data extraction, applications and techniques: A survey. Knowledge-Based Systems 70, s. 301–323. | https://doi.org/10.1016/j.knosys.2014.07.007 ; https://arxiv.org/abs/1207.0246 | 3 | Prehľadový článok; zaraďuje našu prácu medzi techniky web data extraction a ich aplikácie (competitive intelligence). |
| 5 | Hulsebos, M. a kol. (2019). Sherlock: A Deep Learning Approach to Semantic Data Type Detection. KDD 2019. | https://doi.org/10.1145/3292500.3330993 ; https://arxiv.org/abs/1905.10688 | 3, 5 | ML určenie sémantického typu stĺpca z hodnôt; je to alternatíva k našim vzorom hodnôt a klasifikátoru názvov stĺpcov. |
| 6 | Koutras, C. a kol. (2021). Valentine: Evaluating Matching Techniques for Dataset Discovery. ICDE 2021, s. 468–479. | https://doi.org/10.1109/ICDE51399.2021.00047 ; https://arxiv.org/abs/2010.07386 | 3, 5 | Porovnáva techniky schema matchingu nad tabuľkami (lexikálne, inštančné); opiera sa o ne hybridné skórovanie názvov a hodnôt. |
| 7 | Mamdani, E. H., Assilian, S. (1975). An experiment in linguistic synthesis with a fuzzy logic controller. International Journal of Man-Machine Studies 7(1), s. 1–13. | https://doi.org/10.1016/S0020-7373(75)80002-2 | 5 | Pôvodný Mamdaniho fuzzy inferenčný systém, ktorý používame na poradie kandidátskych zoznamov. |
| 8 | Zadeh, L. A. (1965). Fuzzy sets. Information and Control 8(3), s. 338–353. | https://doi.org/10.1016/S0019-9958(65)90241-X | 3, 5 | Základ teórie fuzzy množín a funkcií príslušnosti, ktoré používame pri vstupoch (pokrytie, šum). |
| 9 | Kuhn, H. W. (1955). The Hungarian method for the assignment problem. Naval Research Logistics Quarterly 2(1–2), s. 83–97. | https://doi.org/10.1002/nav.3800020109 | 5 | Maďarský algoritmus pre optimálne priradenie; používame ho na mapovanie stĺpcov zdroja na kanonickú schému. |
| 10 | Huang, W. a kol. (2024). AutoScraper: A Progressive Understanding Web Agent for Web Scraper Generation. EMNLP 2024, s. 2371–2389. | https://doi.org/10.18653/v1/2024.emnlp-main.141 ; https://aclanthology.org/2024.emnlp-main.141/ | 3, 6 | LLM agent generujúci scrapery po úrovniach HTML; priamy reprezentant prístupu, s ktorým porovnávame. |
| 11 | Arora, S. a kol. (2023). Language Models Enable Simple Systems for Generating Structured Views of Heterogeneous Data Lakes (Evaporate). PVLDB 17(2), s. 92–105. | https://doi.org/10.14778/3626292.3626294 ; https://arxiv.org/abs/2304.09433 | 3, 6 | LLM generuje extrakčné funkcie a ich výstupy sa spájajú slabým dohľadom; ukazuje cenu a kompromisy LLM extrakcie voči deterministickej. |

Poznámka k citácii č. 11: PVLDB uvádza ročník 17 s rokom 2023; ak seminár vyžaduje 2024, overte to podľa vydavateľa.

Poznámka: články o LLM scrapingu iba na arXive (napr. Ahluwalia a Wani, arXiv:2406.08246, alebo NEXT-EVAL, arXiv:2505.17125) existujú, ale recenzované vydanie som neoveril, preto nie sú v tabuľke. NEXT-EVAL (porovnanie tradičných a LLM extraktorov záznamov) sa hodí ako doplnok ku kapitole 6, ak ho uvediete ako preprint.

## 2. Zhrnutia troch najdôležitejších prác

### MDR (Liu, Grossman, Zhai, 2003)
**Problém:** Na webových stránkach (produkty, tabuľky) sú dáta v pravidelných záznamoch a treba ich nájsť automaticky bez ručného označovania. **Metóda:** Zo stránky sa vytvorí tag strom. Zavádza sa pojem „generalizovaný uzol“ (susedné uzly s rovnakým rodičom), pomocou ktorého sa definujú dátové oblasti a záznamy zložené z viacerých častí; oblasti sa nachádzajú porovnávaním reťazcov. **Výsledok:** Podľa sekundárneho zhrnutia (neoverené v origináli) dosiahla metóda na 46 stránkach recall 99,8 % a precision 100 %, lepšie ako OMINI a IEPAD. Neskoršia práca uvádza, že MDR nezvláda vnorené záznamy (rieši to NET). **Vzťah k práci:** Naša práca robí podobnú vec, teda hľadá opakované štruktúry v DOM, ale pridáva vykreslenie v prehliadači, divové mriežky a karty a poradie kandidátov fuzzy inferenciou namiesto jednej štruktúrnej heuristiky.

### Sherlock (Hulsebos a kol., 2019)
**Problém:** Detekcia sémantického typu stĺpca je dôležitá pre čistenie dát a schema matching, ale slovníky a regulárne výrazy sú krehké a pokrývajú málo typov. **Metóda:** Viacvstupová hlboká neurónová sieť; trénovaná na 686 765 stĺpcoch z korpusu VizNet s 78 typmi DBpedia (označenie podľa hlavičiek). Každý stĺpec je opísaný 1 588 príznakmi (štatistiky, rozdelenie znakov, word embeddings, paragraph vectors). **Výsledok:** Support-weighted F1 0,89, lepšie než ML baseline, slovníky/regex aj konsenzus crowdsourcingu. **Vzťah k práci:** Je to hodnotovo orientovaná alternatíva k nášmu mapovaniu stĺpcov. My používame ľahší hybrid (TF-IDF znakové n-gramy + logistická regresia, podobnosť s synonymami, vzory hodnôt) a Maďarský algoritmus, bez hlbokej siete, čo je lepšie vysvetliteľné a nepotrebuje veľký korpus.

### AutoScraper (Huang a kol., EMNLP 2024), LLM
**Problém:** Tradičné wrappery sa zle prenášajú medzi stránkami a LLM majú problém s dlhými HTML dokumentmi. **Metóda:** Dvojfázový rámec. Fáza postupného generovania prechádza hierarchiou HTML zhora nadol a LLM vytvára extrakčné pravidlá. Fáza syntézy spája scrapery vytvorené na rôznych stránkach do jedného scrapera pre celú webovú stránku. Autori navrhujú aj metriku vykonateľnosti (executability). Zdrojový kód je publikovaný. **Výsledok:** Presné čísla v tomto prehľade neuvádzam, lebo som ich z výsledkov nepreveril; pred seminárom si ich prečítajte v článku. **Vzťah k práci:** Rovnaký cieľ (automaticky vytvoriť scraper), ale cez LLM. My ho robíme deterministicky: lacnejšie, opakovateľné, bez volaní modelu a vysvetliteľné; cieľom kapitoly 6 je porovnať kvalitu a cenu.

## 3. Pravdepodobné otázky na seminári

**Otázka 1: Prečo nepoužiť rovno LLM, keď sú dnes na extrakciu dát také dobré?**
Odpoveď: LLM prístupy (AutoScraper, Evaporate) fungujú, ale stoja za každé volanie, nie sú plne opakovateľné a ich výsledok sa ťažko zdôvodňuje. Naša metóda je deterministická, lacná pri prevádzke a vysvetliteľná (vidno, prečo bol kandidát vybraný). LLM kvalitu nespochybňujeme, porovnávame ju v kapitole 6 len podľa výsledkov testov.

**Otázka 2: Čím sa vaša detekcia záznamov líši od MDR alebo DEPTA?**
Odpoveď: MDR a DEPTA pracujú na statickom strome tagov a hľadajú opakované podstromy. Naša metóda vykresľuje stránku v headless prehliadači, zvláda aj divové mriežky a karty a kandidátov hodnotí viacerými kritériami naraz (pokrytie kľúčových stĺpcov, typické hodnoty jednotiek, počet záznamov, konzistencia, šum) pomocou Mamdaniho fuzzy inferencie. Kombinácia ľudsky čitateľných pravidiel dovoľuje jemné stupne istoty namiesto tvrdých prahov.

**Otázka 3: Prečo fuzzy logika a Maďarský algoritmus, a nie napr. jeden trénovaný model?**
Odpoveď: Pre poradie kandidátov nemáme veľa označených dát a pravidlá odrážajú doménovú znalosť (Mamdani, Zadeh). Pri mapovaní stĺpcov potrebujeme, aby každý zdrojový stĺpec dostal najviac jeden kanonický stĺpec a naopak; to rieši optimálne priradenie (Kuhn) nad hybridným skóre, ktoré kombinuje klasifikátor, podobnosť reťazcov a vzory hodnôt. Sherlock ukazuje, že hlboký model by bol možný, ale potrebuje veľký korpus a je menej vysvetliteľný.

## 4. BibTeX

Zahrnuté sú len polia, ktoré boli overené. Pri RoadRunner nie je DOI. Pri Sherlock a Valentine nie sú uvedené strany (Sherlock) alebo sú len z výsledkov (Valentine).

```bibtex
@inproceedings{liu2003mdr,
  author    = {Liu, Bing and Grossman, Robert and Zhai, Yanhong},
  title     = {Mining Data Records in Web Pages},
  booktitle = {Proceedings of the 9th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD 2003)},
  year      = {2003},
  pages     = {601--606},
  address   = {Washington, DC},
  doi       = {10.1145/956750.956826}
}

@inproceedings{zhai2005depta,
  author    = {Zhai, Yanhong and Liu, Bing},
  title     = {Web Data Extraction Based on Partial Tree Alignment},
  booktitle = {Proceedings of the 14th International Conference on World Wide Web (WWW 2005)},
  year      = {2005},
  pages     = {76--85},
  address   = {Chiba, Japan},
  doi       = {10.1145/1060745.1060761}
}

@inproceedings{crescenzi2001roadrunner,
  author    = {Crescenzi, Valter and Mecca, Giansalvatore and Merialdo, Paolo},
  title     = {RoadRunner: Towards Automatic Data Extraction from Large Web Sites},
  booktitle = {Proceedings of the 27th International Conference on Very Large Data Bases (VLDB 2001)},
  year      = {2001},
  pages     = {109--118},
  address   = {Roma, Italy},
  publisher = {Morgan Kaufmann},
  url       = {https://iris.uniroma3.it/handle/11590/308040}
}

@article{ferrara2014survey,
  author  = {Ferrara, Emilio and De Meo, Pasquale and Fiumara, Giacomo and Baumgartner, Robert},
  title   = {Web data extraction, applications and techniques: A survey},
  journal = {Knowledge-Based Systems},
  volume  = {70},
  year    = {2014},
  pages   = {301--323},
  doi     = {10.1016/j.knosys.2014.07.007}
}

@inproceedings{hulsebos2019sherlock,
  author    = {Hulsebos, Madelon and Hu, Kevin and Bakker, Michiel and Zgraggen, Emanuel and Satyanarayan, Arvind and Kraska, Tim and Demiralp, {\c{C}}a{\u{g}}atay and Hidalgo, C{\'e}sar},
  title     = {Sherlock: A Deep Learning Approach to Semantic Data Type Detection},
  booktitle = {Proceedings of the 25th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD 2019)},
  year      = {2019},
  address   = {Anchorage, AK, USA},
  doi       = {10.1145/3292500.3330993}
}

@inproceedings{koutras2021valentine,
  author    = {Koutras, Christos and Siachamis, George and Ionescu, Andra and Psarakis, Kyriakos and Brons, Jerry and Fragkoulis, Marios and Lofi, Christoph and Bonifati, Angela and Katsifodimos, Asterios},
  title     = {Valentine: Evaluating Matching Techniques for Dataset Discovery},
  booktitle = {Proceedings of the 37th IEEE International Conference on Data Engineering (ICDE 2021)},
  year      = {2021},
  pages     = {468--479},
  doi       = {10.1109/ICDE51399.2021.00047}
}

@article{mamdani1975experiment,
  author  = {Mamdani, E. H. and Assilian, S.},
  title   = {An experiment in linguistic synthesis with a fuzzy logic controller},
  journal = {International Journal of Man-Machine Studies},
  volume  = {7},
  number  = {1},
  year    = {1975},
  pages   = {1--13},
  doi     = {10.1016/S0020-7373(75)80002-2}
}

@article{zadeh1965fuzzy,
  author  = {Zadeh, L. A.},
  title   = {Fuzzy sets},
  journal = {Information and Control},
  volume  = {8},
  number  = {3},
  year    = {1965},
  pages   = {338--353},
  doi     = {10.1016/S0019-9958(65)90241-X}
}

@article{kuhn1955hungarian,
  author  = {Kuhn, H. W.},
  title   = {The Hungarian method for the assignment problem},
  journal = {Naval Research Logistics Quarterly},
  volume  = {2},
  number  = {1--2},
  year    = {1955},
  pages   = {83--97},
  doi     = {10.1002/nav.3800020109}
}

@inproceedings{huang-etal-2024-autoscraper,
  title     = {{A}uto{S}craper: A Progressive Understanding Web Agent for Web Scraper Generation},
  author    = {Huang, Wenhao and Gu, Zhouhong and Peng, Chenghao and Liang, Jiaqing and Li, Zhixu and Xiao, Yanghua and Wen, Liqian and Chen, Zulong},
  booktitle = {Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing},
  month     = nov,
  year      = {2024},
  address   = {Miami, Florida, USA},
  publisher = {Association for Computational Linguistics},
  url       = {https://aclanthology.org/2024.emnlp-main.141/},
  doi       = {10.18653/v1/2024.emnlp-main.141},
  pages     = {2371--2389}
}

@article{arora2023evaporate,
  author  = {Arora, Simran and Yang, Brandon and Eyuboglu, Sabri and Narayan, Avanika and Hojel, Andrew and Trummer, Immanuel and R{\'e}, Christopher},
  title   = {Language Models Enable Simple Systems for Generating Structured Views of Heterogeneous Data Lakes},
  journal = {Proceedings of the VLDB Endowment},
  volume  = {17},
  number  = {2},
  year    = {2023},
  pages   = {92--105},
  doi     = {10.14778/3626292.3626294}
}
```
