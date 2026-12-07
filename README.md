Household Final Size Data
================

This repository contains a collection of final size data set of disease
outbreaks in households. The data sets are collected from published
studies and presented here in a harmonized format. Final size data
reports only the final size of an outbreak, i.e. the number of cases
among those initially susceptible. It does not contain any more detailed
information such as individual level data (infection status or age and
so on) or about infection status over time.

Currently the collection contains 95 data sets from 57 publications. The
data are on respiratory diseases, primarily influenza and COVID-19.

If you spot any errors or know of any other data set that could be
included in the database, don’t hesitate to reach out.

The files in this repository:

- `final_size_db_v_1_0.parquet` The main data set file.

- `Data Sets Notes.md` Additional details about each data set, in a
  semi-structures format, such as disease subtype, study design, and
  details about data extraction.

- `data set references.bib` bibliography file for all data sources.

Keywords: Epidemiology, Final Size Data; Infectious Diseases; Open Data

## Getting started

The data sets are found in the file `final_size_db_v_1_0.parquet`.

``` r
library(nanoparquet)

household_data <- read_parquet('final_size_db_v_1_0.parquet')

# Quick look at the first few rows
head(household_data, n = 18)
```

    ##             publication   disease        data_type I0 S0 Ifinal  N    data_set
    ## 1  Azman, et al. (2013) Influenza case ascertained  1  1      0  2     Control
    ## 2  Azman, et al. (2013) Influenza case ascertained  1  1      1  1     Control
    ## 3  Azman, et al. (2013) Influenza case ascertained  1  2      0  3     Control
    ## 4  Azman, et al. (2013) Influenza case ascertained  1  2      2  3     Control
    ## 5  Azman, et al. (2013) Influenza case ascertained  1  3      0 10     Control
    ## 6  Azman, et al. (2013) Influenza case ascertained  1  3      1  5     Control
    ## 7  Azman, et al. (2013) Influenza case ascertained  1  3      2  2     Control
    ## 8  Azman, et al. (2013) Influenza case ascertained  1  3      3  2     Control
    ## 9  Azman, et al. (2013) Influenza case ascertained  1  4      0  3     Control
    ## 10 Azman, et al. (2013) Influenza case ascertained  1  4      1  3     Control
    ## 11 Azman, et al. (2013) Influenza case ascertained  1  4      2  2     Control
    ## 12 Azman, et al. (2013) Influenza case ascertained  1  4      4  1     Control
    ## 13 Azman, et al. (2013) Influenza case ascertained  1  5      0  3     Control
    ## 14 Azman, et al. (2013) Influenza case ascertained  1  5      1  1     Control
    ## 15 Azman, et al. (2013) Influenza case ascertained  1  5      3  3     Control
    ## 16 Azman, et al. (2013) Influenza case ascertained  1  1      0  3 Influenza A
    ## 17 Azman, et al. (2013) Influenza case ascertained  1  1      1  2 Influenza A
    ## 18 Azman, et al. (2013) Influenza case ascertained  1  2      0  6 Influenza A

The data set contains the following variables:

- **publication**: The publication where the data is sourced from
- **disease**: A high-level categorization of the disease. No
  information about subtypes or strains is provided. See the ‘Data Sets
  Notes.md’ or the original publications for more details.
- **data_type**: What kind of study design used to gather the data,
  typically *case ascertained* or *cohort*. Se below for more details.
- **I0**: The number of primary cases.
- **S0**: The number of initially susceptible household members.
- **Ifinal**: The number of cases among the initially susceptible
  household members.
- **N**: The number of households. Categories with N=0 is not included
  in the database.
- **data_set**: For some publications several data sets are available,
  typically given by intervention group or pathogen sub type or
  geography. See the ‘Data Sets Notes.md’ or the original publications
  for more details.

There are two main categories of `data_type`, *case ascertained* or
*cohort*, describing an important aspect of the overall study design,
which matter when interpreting the data or use it in modelling. In a
case ascertained study the households are recruited when an index case
is identified. The size of the household (the number of household
members) in a case ascertained study is ‘I0’ + ‘S0’. In case ascertained
studies, households must usually have at least one other susceptible
household member to be included.

In a cohort study the households are recruited prospectively, before any
case is identified, and it is possible that no case develops during the
followup period. In cohort studies ‘I0’ is set to missing (‘NA’) as the
number of index, or primary cases, is unknown. The household size is
‘S0’ in cohort studies. Single-individual households is often included
in cohort studies.

A third category is ‘pseudo case ascertained’, which currently only
applies to one study (House, et al. (2022)). This is actually a cohort
study, but the paper presented only numbers on households with at least
one case, but not on households with no cases.

## Methodology

The final size data sets are gathered from the literature. I reviewed
all papers cited in systematic reviews of household transmission in
influenza (Tsang, et al. (2016); Dahlgren, et al. (2021); House, et al
(2012)), COVID-19 (Madewell, et al. (2020); Madewell, et al. (2021);
Madewell, et al. (2022); Uthman, et al. (2024)) and whooping cough
(Craig, et al. (2020)). I have also made some unsystematic searches on
PubMed and open data repositories and followed some references in the
reviewed papers.

Details about the data extraction process, as well as some more
information about each study, is given in the ‘Data Sets Notes.md’ file.
I can also recommend looking at the cited review papers above for more
systematic considerations of each publication. For some studies more
detailed data is available, which is also described in the ‘Data Sets
Notes.md’ file.

The final size data format is primarily applicable for smaller closed
populations and diseases that follow a Susceptible-Infected-Recovered
(SIR) type dynamic with outbreaks that resolves within a few weeks time.
This limits what kind of diseases are applicable for inclusion and why
the data collection currently is limited to households.

## References

1.  House T, Inglis N, Ross JV, Wilson F, Suleman S, Edeghere O, et
    al. Estimation of outbreak severity and transmissibility: Influenza
    A(H1N1)pdm09 in households. BMC Med. 2012 Dec;10(1):117.
    <doi:10.1186/1741-7015-10-117>
2.  Madewell ZJ, Yang Y, Longini IM, Halloran ME, Dean NE. Factors
    Associated With Household Transmission of SARS-CoV-2: An Updated
    Systematic Review and Meta-analysis. JAMA Netw Open. 2021 Aug
    27;4(8):e2122240. <doi:10.1001/jamanetworkopen.2021.22240>
3.  Madewell ZJ, Yang Y, Longini IM, Halloran ME, Dean NE. Household
    Transmission of SARS-CoV-2: A Systematic Review and Meta-analysis.
    JAMA Netw Open. 2020 Dec 14;3(12):e2031756.
    <doi:10.1001/jamanetworkopen.2020.31756>
4.  Madewell ZJ, Yang Y, Longini IM, Halloran ME, Dean NE. Household
    Secondary Attack Rates of SARS-CoV-2 by Variant and Vaccination
    Status: An Updated Systematic Review and Meta-analysis. JAMA Netw
    Open. 2022 Apr 28;5(4):e229317.
    <doi:10.1001/jamanetworkopen.2022.9317>
5.  Uthman OA, Lyngse FP, Anjorin S, Hauer B, Hakki S, Martinez DA, et
    al. Susceptibility and infectiousness of SARS-CoV-2 in children
    versus adults, by variant (wild-type, alpha, delta): A systematic
    review and meta-analysis of household contact studies. PLOS ONE.
    2024 Sep 6;19(9):e0306740. <doi:10.1371/journal.pone.0306740>
6.  Craig R, Kunkel E, Crowcroft NS, Fitzpatrick MC, De Melker H,
    Althouse BM, et al. Asymptomatic Infection and Transmission of
    Pertussis in Households: A Systematic Review. Clinical Infectious
    Diseases. 2020 Jan 1;70(1):152–61. <doi:10.1093/cid/ciz531>
7.  Dahlgren FS, Foppa IM, Stockwell MS, Vargas CY, LaRussa P, Reed C.
    Household transmission of influenza A and B within a prospective
    cohort during the 2013‐2014 and 2014‐2015 seasons. Statistics in
    Medicine. 2021 Dec 10;40(28):6260–76. <doi:10.1002/sim.9181>
8.  Tsang TK, Lau LLH, Cauchemez S, Cowling BJ. Household Transmission
    of Influenza Virus. Trends in Microbiology. 2016 Feb;24(2):123–33.
    <doi:10.1016/j.tim.2015.10.012>

### Data sets

1.  Azman AS, Stark JH, Althouse BM, Vukotich CJ, Stebbins S, Burke DS,
    et al. Household transmission of influenza A and B in a school-based
    study of non-pharmaceutical interventions. Epidemics. 2013
    Dec;5(4):181–6. <doi:10.1016/j.epidem.2013.09.001> PubMed PMID:
    24267874.
2.  Beale S, Lewer D, Aldridge RW, Johnson AM, Zambon M, Hayward A, et
    al. Household transmission of seasonal coronavirus infections:
    Results from the Flu Watch cohort study. Wellcome Open Res. 2020 Jun
    19;5:145. <doi:10.12688/wellcomeopenres.16055.1>
3.  Bernardes-Souza B, Júnior SRC, Santos CA, Neto RMDN, Bottega FDC,
    Godoy DC, et al. Logistics Workers Are a Key Factor for SARS-CoV-2
    Spread in Brazilian Small Towns: Case-Control Study. JMIR Public
    Health Surveill. 2021 Sep 1;7(9):e30406. <doi:10.2196/30406>
4.  Bi Q, Lessler J, Eckerle I, Lauer SA, Kaiser L, Vuilleumier N, et
    al. Insights into household transmission of SARS-CoV-2 from a
    population-based serological survey. Nat Commun. 2021 Jun
    15;12(1):3643. <doi:10.1038/s41467-021-23733-5>
5.  Carazo S, Laliberté D, Villeneuve J, Martin R, Deshaies P, Denis G,
    et al. Characterization and evolution of infection control practices
    among severe acute respiratory coronavirus virus 2
    (SARS-CoV-2)–infected healthcare workers in acute-care hospitals and
    long-term care facilities in Québec, Canada, Spring 2020. Infect
    Control Hosp Epidemiol. 2022 Apr;43(4):481–9.
    <doi:10.1017/ice.2021.160>
6.  Cauchemez S, Carrat F, Viboud C, Valleron AJ, Boëlle PY. A Bayesian
    MCMC approach to study transmission of influenza: application to
    household longitudinal data. Statistics in Medicine. 2004 Nov
    30;23(22):3469–87. <doi:10.1002/sim.1912>
7.  Cauchemez S, Donnelly CA, Reed C, Ghani AC, Fraser C, Kent CK, et
    al. Household Transmission of 2009 Pandemic Influenza A (H1N1) Virus
    in the United States. N Engl J Med. 2009 Dec 31;361(27):2619–27.
    <doi:10.1056/NEJMoa0905498>
8.  Cauchemez S, Ferguson NM, Fox A, Mai LQ, Thanh LT, Thai PQ, et
    al. Determinants of Influenza Transmission in South East Asia:
    Insights from a Household Cohort Study in Vietnam. Belshaw R,
    editor. PLoS Pathog. 2014 Aug 21;10(8):e1004310.
    <doi:10.1371/journal.ppat.1004310>
9.  Dattner I, Goldberg Y, Katriel G, Yaari R, Gal N, Miron Y, et
    al. The role of children in the spread of COVID-19: Using household
    data from Bnei Brak, Israel, to estimate the relative susceptibility
    and infectivity of children. Lloyd-Smith J, editor. PLoS Comput
    Biol. 2021 Feb 11;17(2):e1008559. <doi:10.1371/journal.pcbi.1008559>
10. De Greeff SC, De Melker HE, Westerhof A, Schellekens JFP, Mooi FR,
    Van Boven M. Estimation of Household Transmission Rates of Pertussis
    and the Effect of Cocooning Vaccination Strategies on Infant
    Pertussis. Epidemiology. 2012 Nov;23(6):852–60.
    <doi:10.1097/EDE.0b013e31826c2b9e>
11. Doung-ngern P, Suphanchaimat R, Panjangampatthana A, Janekrongtham
    C, Ruampoom D, Daochaeng N, et al. Case-Control Study of Use of
    Personal Protective Measures and Risk for SARS-CoV 2 Infection,
    Thailand. Emerg Infect Dis. 2020 Nov;26(11):2607–16.
    <doi:10.3201/eid2611.203003>
12. Dutta S, Kaur RJ, Bhardwaj P, Charan J, Bist SKS, Detha MD, et
    al. Household Transmission of COVID-19: A Cross-Sectional Study.
    IDR. 2020 Dec;Volume 13:4637–42. <doi:10.2147/IDR.S285446>
13. Endo A, Uchida M, Kucharski AJ, Funk S. Fine-scale family structure
    shapes influenza transmission risk in households: Insights from
    primary schools in Matsumoto city, 2014/15. Viboud C, editor. PLoS
    Comput Biol. 2019 Dec 26;15(12):e1007589.
    <doi:10.1371/journal.pcbi.1007589>
14. Fraser C, Cummings DAT, Klinkenberg D, Burke DS, Ferguson NM.
    Influenza Transmission in Households During the 1918 Pandemic.
    American Journal of Epidemiology. 2011 Sep 1;174(5):505–14.
    <doi:10.1093/aje/kwr122>
15. Hart WS, Abbott S, Endo A, Hellewell J, Miller E, Andrews N, et
    al. Inference of the SARS-CoV-2 generation time using UK household
    data. eLife. 2022 Feb 9;11:e70767. <doi:10.7554/eLife.70767>
16. Hope-Simpson RE. First outbreak of Hong Kong influenza in a general
    practice population in Great Britain. A field and laboratory study.
    Br Med J. 1970 Jul 11;3(5714):74–7. <doi:10.1136/bmj.3.5714.74>
    PubMed PMID: 5428780; PubMed Central PMCID: PMC1701075.
17. House T, Riley H, Pellis L, Pouwels KB, Bacon S, Eidukas A, et
    al. Inferring risks of coronavirus transmission from community
    household data. Stat Methods Med Res. 2022 Sep;31(9):1738–56.
    <doi:10.1177/09622802211055853>
18. Hoy G, Cortier T, Maier HE, Kuan G, Lopez R, Sanchez N, et
    al. Anti-neuraminidase and anti-HA stalk antibodies reduce the
    susceptibility to and infectivity of influenza A/H3N2 virus. Nat
    Commun. 2025 Dec 11;16(1):10910. <doi:10.1038/s41467-025-65283-0>
19. Hsu CY, Wang JT, Huang KC, Fan ACH, Yeh YP, Chen SLS. Household
    transmission but without the community-acquired outbreak of COVID-19
    in Taiwan. Journal of the Formosan Medical Association. 2021
    Jun;120:S38–45. <doi:10.1016/j.jfma.2021.04.021>
20. Hsu CY, Yen AMF, Chen LS, Chen HH. Surveillance of influenza from
    household to community in Taiwan. Trans R Soc Trop Med Hyg. 2014
    Apr;108(4):213–20. <doi:10.1093/trstmh/tru023> PubMed PMID:
    24627426.
21. Hubiche T, Phan A, Leducq S, Rapp J, Fertitta L, Aubert H, et
    al. Acute acral eruptions in children during the COVID-19 pandemic:
    Characteristics of 103 children and their family clusters. Annales
    de Dermatologie et de Vénéréologie. 2021 Jun;148(2):94–100.
    <doi:10.1016/j.annder.2020.11.005>
22. Ji J, Viloria Winnett A, Shelby N, Reyes JA, Schlenker NW, Davich H,
    et al. Index cases first identified by nasal-swab rapid COVID-19
    tests had more transmission to household contacts than cases
    identified by other test types. Licciardi PV, editor. PLoS ONE. 2023
    Oct 5;18(10):e0292389. <doi:10.1371/journal.pone.0292389>
23. Julin CH, Robertson AH, Hungnes O, Tunheim G, Bekkevold T, Laake I,
    et al. Household Transmission of SARS-CoV-2: A Prospective
    Longitudinal Study Showing Higher Viral Load and Increased
    Transmissibility of the Alpha Variant Compared to Previous Strains.
    Microorganisms. 2021 Nov 17;9(11):2371.
    <doi:10.3390/microorganisms9112371>
24. Kara EO, Campbell H, Ribeiro S, Fry NK, Litt D, Eletu S, et
    al. Survey of Household Contacts of Infants With
    Laboratory-confirmed Pertussis Infection During a National Pertussis
    Outbreak in England and Wales. Pediatric Infectious Disease Journal.
    2017 Feb;36(2):140–5. <doi:10.1097/INF.0000000000001378>
25. Kleynhans J, Dall’Amico L, Gauvin L, Tizzoni M, Maloma L, Walaza S,
    et al. Association of close-range contact patterns with SARS-CoV-2:
    a household transmission study. eLife. 2023 Jul 18;12:e84753.
    <doi:10.7554/eLife.84753>
26. Koureas M, Speletas M, Bogogiannidou Z, Babalis D, Pinakas V, Pinaka
    O, et al. Transmission Dynamics of SARS-CoV-2 during an Outbreak in
    a Roma Community in Thessaly, Greece—Control Measures and Lessons
    Learned. IJERPH. 2021 Mar 11;18(6):2878.
    <doi:10.3390/ijerph18062878>
27. Lavezzo E, Franchin E, Ciavarella C, Cuomo-Dannenburg G, Barzon L,
    Del Vecchio C, et al. Suppression of a SARS-CoV-2 outbreak in the
    Italian municipality of Vo’. Nature. 2020 Aug 20;584(7821):425–9.
    <doi:10.1038/s41586-020-2488-1>
28. Laxminarayan R, Wahl B, Dudala SR, Gopal K, Mohan B C, Neelima S, et
    al. Epidemiology and transmission dynamics of COVID-19 in two Indian
    states. Science. 2020 Nov 6;370(6517):691–7.
    <doi:10.1126/science.abd7672>
29. Layan M, Gilboa M, Gonen T, Goldenfeld M, Meltzer L, Andronico A, et
    al. Impact of BNT162b2 Vaccination and Isolation on SARS-CoV-2
    Transmission in Israeli Households: An Observational Study. American
    Journal of Epidemiology. 2022 Jun 27;191(7):1224–34.
    <doi:10.1093/aje/kwac042>
30. Li M, Wang H, Song B, Ma J, 1 College of Science, Donghua
    University, Shanghai 201620, China, 2 Department of Applied
    Mathematics and Statistics, Montclair State University, Montclair,
    NJ 07043, USA, et al. The spread of influenza-like-illness within
    the household in Shanghai, China. Mathematical Biosciences and
    Engineering. 2020;17(2):1889–900. <doi:10.3934/mbe.2020099>
31. Longini IM, Koopman JS, Monto AS, Fox JP. Estimating household and
    community transmission parameters for influenza. Am J Epidemiol.
    1982 May;115(5):736–51. <doi:10.1093/oxfordjournals.aje.a113356>
    PubMed PMID: 7081204.
32. Longini IM, Monto AS, Koopman JS. Statistical Procedures for
    Estimating the Community Probability of Illness in Family Studies:
    Rhinovirus and Influenza. Int J Epidemiol. 1984;13(1):99–106.
    <doi:10.1093/ije/13.1.99>
33. Longini IM, Koopman JS, Haber M, Cotsonis GA. STATISTICAL INFERENCE
    FOR INFECTIOUS DISEASES. American Journal of Epidemiology. 1988
    Oct;128(4):845–59. <doi:10.1093/oxfordjournals.aje.a115038>
34. Looker C, Carville K, Grant K, Kelly H. Influenza A (H1N1) in
    Victoria, Australia: a community case series and analysis of
    household transmission. PLoS One. 2010 Oct 28;5(10):e13702.
    <doi:10.1371/journal.pone.0013702> PubMed PMID: 21060887; PubMed
    Central PMCID: PMC2965654.
35. Lyngse FP, Kirkeby C, Halasa T, Andreasen V, Skov RL, Møller FT, et
    al. Nationwide study on SARS-CoV-2 transmission within households
    from lockdown to reopening, Denmark, 27 February 2020 to 1
    August 2020. Eurosurveillance. 2022 Feb 10;27(6).
    <doi:10.2807/1560-7917.ES.2022.27.6.2001800>
36. Maltezou HC, Vorou R, Papadima K, Kossyvakis A, Spanakis N, Gioula
    G, et al. Transmission dynamics of SARS‐CoV‐2 within families with
    children in Greece: A study of 23 clusters. Journal of Medical
    Virology. 2021 Mar;93(3):1414–20. <doi:10.1002/jmv.26394>
37. Méndez-Echevarría A, Sainz T, De Felipe B, Alcolea S, Olbrich P,
    Goycochea-Valdivia WA, et al. High Rates of SARS-CoV-2 Family
    Transmission in Children of Healthcare Workers During the First
    Pandemic Wave in Madrid, Spain: Serologic Study. Pediatric
    Infectious Disease Journal. 2021 May;40(5):e185–8.
    <doi:10.1097/INF.0000000000003088>
38. Nishiura H, Chowell G. Household and community transmission of the
    Asian influenza A (H2N2) and influenza B viruses in 1957 and 1961.
    Southeast Asian J Trop Med Public Health. 2007 Nov;38(6):1075–83.
    PubMed PMID: 18613549.
39. Peltola V, Teros-Jaakkola T, Rulli M, Toivonen L, Broberg E, Waris
    M, et al. Pandemic influenza A (H1N1) virus in households with young
    children. Influenza Other Respir Viruses. 2012 May;6(3):e21-24.
    <doi:10.1111/j.1750-2659.2011.00289.x> PubMed PMID: 21951638; PubMed
    Central PMCID: PMC4941674.
40. Posfay-Barbe KM, Wagner N, Gauthey M, Moussaoui D, Loevy N, Diana A,
    et al. COVID-19 in Children and the Dynamics of Infection in
    Families. Pediatrics. 2020 Aug 1;146(2):e20201576.
    <doi:10.1542/peds.2020-1576>
41. Prunas O, Warren JL, Crawford FW, Gazit S, Patalon T, Weinberger DM,
    et al. Vaccination with BNT162b2 reduces transmission of SARS-CoV-2
    to household contacts in Israel. Science. 2022 Mar
    11;375(6585):1151–4. <doi:10.1126/science.abl4292>
42. Reukers DFM, Van Boven M, Meijer A, Rots N, Reusken C, Roof I, et
    al. High Infection Secondary Attack Rates of Severe Acute
    Respiratory Syndrome Coronavirus 2 in Dutch Households Revealed by
    Dense Sampling. Clinical Infectious Diseases. 2022 Jan 7;74(1):52–8.
    <doi:10.1093/cid/ciab237>
43. Sachdev DD, Chew Ng R, Sankaran M, Ernst A, Hernandez KT, Servellita
    V, et al. Contact-Tracing Outcomes Among Household Contacts of Fully
    Vaccinated Coronavirus Disease 2019 (COVID-19) Patients: San
    Francisco, California, 29 January–2 July 2021. Clinical Infectious
    Diseases. 2022 Aug 24;75(1):e267–75. <doi:10.1093/cid/ciab1042>
44. Silveira MF, Barros AJD, Horta BL, Pellanda LC, Victora GD,
    Dellagostin OA, et al. Population-based surveys of antibodies
    against SARS-CoV-2 in Southern Brazil. Nat Med. 2020
    Aug;26(8):1196–9. <doi:10.1038/s41591-020-0992-3>
45. Simpson REH, Sutherland I. DOES INFLUENZA SPREAD WITHIN THE
    HOUSEHOLD ? The Lancet. 1954 Apr;263(6814):721–6.
    <doi:10.1016/S0140-6736(54)92126-1>
46. Song JS, Lee J, Kim M, Jeong HS, Kim MS, Kim SG, et al. Serial
    Intervals and Household Transmission of SARS-CoV-2 Omicron Variant,
    South Korea, 2021. Emerg Infect Dis. 2022 Mar;28(3):756–9.
    <doi:10.3201/eid2803.212607>
47. Sugimoto JD, Borse NN, Ta ML, Stockman LJ, Fischer GE, Yang Y, et
    al. The effect of age on transmission of 2009 pandemic influenza A
    (H1N1) in a camp and associated households. Epidemiology. 2011
    Mar;22(2):180–7. <doi:10.1097/EDE.0b013e3182060ca5> PubMed PMID:
    21233714; PubMed Central PMCID: PMC3755879.
48. Sugiyama H. Some Statistical Contributions to the Health Sciences.
    Osaka City Medical journal. 1960;1(6).
49. Teherani MF, Kao CM, Camacho-Gonzalez A, Banskota S, Shane AL, Linam
    WM, et al. Burden of Illness in Households With Severe Acute
    Respiratory Syndrome Coronavirus 2–Infected Children. Journal of the
    Pediatric Infectious Diseases Society. 2020 Nov 10;9(5):613–6.
    <doi:10.1093/jpids/piaa097>
50. Tibebu S, A. Brown K, Daneman N, Paul LA, Buchan SA. Household
    secondary attack rate of COVID-19 by household size and index case
    characteristics \[Internet\]. 2021 \[cited 2024 Apr 29\]. Available
    from: <http://medrxiv.org/lookup/doi/10.1101/2021.02.23.21252287>
    <doi:10.1101/2021.02.23.21252287>
51. Toth DJA, Beams AB, Keegan LT, Zhang Y, Greene T, Orleans B, et
    al. High variability in transmission of SARS-CoV-2 within households
    and implications for control. Elhadi M, editor. PLoS ONE. 2021 Nov
    10;16(11):e0259097. <doi:10.1371/journal.pone.0259097>
52. Toth DJA, Sheets TR, Beams AB, Ahmed SM, Seegert N, Love J, et
    al. Model-based estimates of age-structured SARS-CoV-2 epidemiology
    in households. BMC Public Health. 2024 Oct 25;24(1):2965.
    <doi:10.1186/s12889-024-20308-z>
53. Tsang TK, Fang VJ, Chan KH, Ip DKM, Leung GM, Peiris JSM, et
    al. Individual Correlates of Infectivity of Influenza A Virus
    Infections in Households. Krammer F, editor. PLoS ONE. 2016 May
    6;11(5):e0154418. <doi:10.1371/journal.pone.0154418>
54. Tsang TK, Wang C, Fang VJ, Perera RAPM, So HC, Ip DKM, et
    al. Indirect Protection from Vaccinating Children against Influenza
    A Virus Infection in Households. Viruses. 2022 Sep 21;14(10):2097.
    <doi:10.3390/v14102097>
55. van Boven M, Donker T, van der Lubben M, van Gageldonk-Lafeber RB,
    te Beest DE, Koopmans M, et al. Transmission of novel influenza
    A(H1N1) in households with post-exposure antiviral prophylaxis. PLoS
    One. 2010 Jul 7;5(7):e11442. <doi:10.1371/journal.pone.0011442>
    PubMed PMID: 20628642; PubMed Central PMCID: PMC2898802.
56. Van Boven M, Van Dorp CH, Westerhof I, Jaddoe V, Heuvelman V, Duijts
    L, et al. Estimation of introduction and transmission rates of
    SARS-CoV-2 in a prospective household study. Britton T, editor. PLoS
    Comput Biol. 2024 Jan 29;20(1):e1011832.
    <doi:10.1371/journal.pcbi.1011832>
57. Wilkinson K, Chen X, Shaw S. Secondary attack rate of COVID-19 in
    household contacts in the Winnipeg Health Region, Canada. Can J
    Public Health. 2021 Feb;112(1):12–6.
    <doi:10.17269/s41997-020-00451-x>
