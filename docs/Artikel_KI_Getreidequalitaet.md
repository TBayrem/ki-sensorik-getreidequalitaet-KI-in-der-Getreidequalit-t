# Getreidequalität mit KI und Sensorik: Was sich lohnt und was offen bleibt

*Von Bayrem Trabelsi, gemeinsam mit Ismail Cadi. Studienarbeit im Modul Angewandte Konzepte der Künstlichen Intelligenz (M.Sc. Wirtschaftsinformatik, Hochschule Worms, SoSe 2025, Betreuung: Prof. Dr. Oliver Gloger).*

---

## Die Frage

Die Qualitätsprüfung von Getreide ist aufwendig. Proben werden entnommen, im Labor geprüft, Schädlinge und Krankheiten werden oft spät erkannt. Wir haben untersucht, ob **Sensortechnik kombiniert mit KI** diese Qualitätssicherung automatisieren und verbessern kann, und ob sich das wirtschaftlich lohnt. Es ist eine reine Literaturarbeit ohne eigenes Modell.

## Drei Sensortechnologien

| Technik | Stärke |
|---|---|
| Nahinfrarot-Spektroskopie (NIR) | zerstörungsfreie Messung von Protein und Feuchtigkeit |
| Hyperspektralanalyse | erkennt Schädlinge, Krankheiten und Nährstoffmängel [1], [2] |
| Röntgen | zeigt innere Schäden, ist aber teuer |

## Was KI beiträgt

Convolutional Neural Networks (CNN) erreichen laut Literatur die besten Ergebnisse in der Bildanalyse, besonders in Kombination mit Spektraldaten (Multisensor-Fusion). Einen aktuellen Überblick zu Deep Learning mit Hyperspektraldaten geben [1] und [2]. Ein Beispiel aus der Arbeit: Netzflecken und physiologische Blattfleckenkrankheit bei Gerste sind spektral kaum zu unterscheiden. Erst die Fusion mehrerer Sensoren macht die Unterscheidung zuverlässiger.

Die Qualitätsparameter unterscheiden sich je nach Kultur (Weizen, Roggen, Gerste, Mais), deshalb braucht jede Kultur eigene Modelle und Daten.

## Rechnet sich das?

Nach den von uns ausgewerteten Quellen (unter anderem DLG und Landwirtschaftskammer Niedersachsen, [3]) liegen die Investitionen bei etwa **16.000 bis 36.000 € je System** und die Amortisation bei etwa **3 bis 5 Jahren**. Das sind Literaturwerte, keine Messungen, und sie hängen stark von Betriebsgröße und Nutzung ab.

## Offene Punkte

- **Trainingsdaten:** Für gute Modelle braucht es repräsentative, sauber gelabelte Daten über Jahre, Standorte und Sorten.
- **Echtzeit auf dem Feld:** Schnelle Auswertung auf Feldrobotern erfordert Edge Computing.

## Grenzen der Arbeit

- Wir haben **kein eigenes Modell trainiert** und keine eigenen Daten erhoben.
- Die Wirtschaftlichkeit beruht auf **Literaturwerten und Annahmen**.

## Was ich mitnehme

- **Sensorik und KI ergänzen sich.** Welche Technik passt, hängt vom Ziel ab (Inhaltsstoffe, Schädlinge, innere Schäden).
- **Auch bei KI-Projekten zählt die Wirtschaftlichkeit.** Eine Technologie ist erst dann sinnvoll, wenn Investition und Nutzen nachvollziehbar sind.
- **Daten sind die Engstelle:** Ohne repräsentative Trainingsdaten bleibt jedes Modell eine Studie.

## Quellen

1. Zidi, F. A., Ouafi, A., Bougourzi, F., Distante, C., Taleb-Ahmed, A. (2025): Advancing Wheat Crop Analysis: A Survey of Deep Learning Approaches Using Hyperspectral Imaging. arXiv:2505.00805. https://arxiv.org/abs/2505.00805
2. Advances in Hyperspectral Imaging Technology for Grain Quality and Safety Detection: A Review. PubMed Central, PMC12428264 (Autor:innen nicht geprüft). https://pmc.ncbi.nlm.nih.gov/articles/PMC12428264
3. Kostenangaben nach DLG und Landwirtschaftskammer Niedersachsen, wie in der Studienarbeit zitiert (Einzelquellen im Literaturverzeichnis der Studienarbeit).

*Hinweis: Preise, Herstellerangaben und Aussagen zu Produkten geben den Stand der jeweiligen Studienarbeit wieder. Alle Links wurden zuletzt im November 2026 gesucht oder abgerufen; Quellen mit dem Vermerk "wie in der Studienarbeit zitiert" sind dort im Literaturverzeichnis nachzuschlagen.*

---

*Ich suche zum 01.03.2027 den Einstieg als Junior IT Consultant oder IT Business Analyst. [LinkedIn](https://linkedin.com/in/bayremtrabelsi)*